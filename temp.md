### <mark>WIP</mark> ✏️ 

change the icon: `optgroup = page->new_optgroup(L("Non-planar layers (experimental)"), L"non_planar_slicing");`
The filename is `OrcaSlicer/resources/images/non_planar_slicing.svg`

<img width="398" height="95" alt="image" src="https://github.com/user-attachments/assets/13d1055f-4530-484e-b455-caf8e6931e77" />


**Skip if non-planar is not active**

```
void
PrintObject::detect_nonplanar_surfaces()
{
    //skip if not active
    if(!m_config.use_nonplanar_layers.value) return;
```

drawing functions:

- PrintObject.cpp --- layerm->export_region_slices_to_svg_debug("3_discover_vertical_shells-initial");
- Layer.cpp --- void Layer::export_region_slices_to_svg(const char *path) const

--- ❗ 

- layerm->export_region_slices_to_svg_debug("3_discover_vertical_shells-initial");
layerm->export_region_fill_surfaces_to_svg_debug("0_detect_nonplanar_surfaces");

- void Layer::export_region_fill_surfaces_to_svg(const char *path) const
- void Layer::export_lslices_polygons_to_svg_debug(const char *name) const

- void LayerRegion::export_region_fill_surfaces_to_svg(const char *path) const

//layer->export_region_slices_to_svg_debug("layer_before_conical_overhang");
//upper_layer->export_region_slices_to_svg_debug("upper_layer_before_conical_overhang");


---

NB!

```c++
PrintObject.cpp -> void PrintObject::make_perimeters()
// AP: draw
    {
        Layer layer = *m_layers[4];
        LayerRegion layerm = *m_layers[4]->get_region(0);
        layerm.export_region_slices_to_svg_debug("layerm_slice");
        layerm.export_region_fill_surfaces_to_svg_debug("layerm_surface");
        layerm.export_region_slices_to_svg("layerm_slice2");
        
        //layer.export_region_slices_to_svg("layer_region_slice");
        layer.export_region_slices_to_svg_debug("layer_region_slice");
        layer.export_region_fill_surfaces_to_svg_debug("layer_fill_surfaces");
        layer.export_lslices_polygons_to_svg_debug("layer_lslices_polygons");
    }
```


![LayerRegion-4-slices-layerm_slice-0](https://github.com/user-attachments/assets/74615d3b-cbdc-4304-b001-5e73a7e2d75a)



```c++
void Layer::export_region_slices_to_svg(const char *path) const
{
    BoundingBox bbox;
    for (const auto *region : m_regions)
        for (const auto &surface : region->slices.surfaces)
            bbox.merge(get_extents(surface.expolygon));
    Point legend_size = export_surface_type_legend_to_svg_box_size();
    Point legend_pos(bbox.min(0), bbox.max(1));
    bbox.merge(Point(std::max(bbox.min(0) + legend_size(0), bbox.max(0)), bbox.max(1) + legend_size(1)));

    SVG svg(path, bbox);
    const float transparency = 0.5f;
    for (const auto *region : m_regions)
        for (const auto &surface : region->slices.surfaces)
            svg.draw(surface.expolygon, surface_type_to_color_name(surface.surface_type), transparency);
    export_surface_type_legend_to_svg(svg, legend_pos);
    svg.Close(); 
}
```


```python
void LayerRegion::export_region_slices_to_svg(const char *path) const
{
    BoundingBox bbox;
    for (Surfaces::const_iterator surface = this->slices.surfaces.begin(); surface != this->slices.surfaces.end(); ++surface)
        bbox.merge(get_extents(surface->expolygon));
    Point legend_size = export_surface_type_legend_to_svg_box_size();
    Point legend_pos(bbox.min(0), bbox.max(1));
    bbox.merge(Point(std::max(bbox.min(0) + legend_size(0), bbox.max(0)), bbox.max(1) + legend_size(1)));

    SVG svg(path, bbox);
    const float transparency = 0.5f;
    for (Surfaces::const_iterator surface = this->slices.surfaces.begin(); surface != this->slices.surfaces.end(); ++surface)
        svg.draw(surface->expolygon, surface_type_to_color_name(surface->surface_type), transparency);
    for (Surfaces::const_iterator surface = this->fill_surfaces.surfaces.begin(); surface != this->fill_surfaces.surfaces.end(); ++surface)
        svg.draw(surface->expolygon.lines(), surface_type_to_color_name(surface->surface_type));
    export_surface_type_legend_to_svg(svg, legend_pos);
    svg.Close();
}
```

Test object: regular slicing

| Source STL model  | Regular slicing |
| ------------- | ------------- |
| <img height="200" src="https://github.com/user-attachments/assets/4943d498-0330-4020-b9d0-294793939134" />  | <img height="200" src="https://github.com/user-attachments/assets/69cfc08d-b2df-4bf3-ac4f-d0b42fc397b1" /> |

<img width="729" height="473" alt="image" src="https://github.com/user-attachments/assets/10c44ddd-c1a7-4ad7-b85b-58e55e79a1a8" />


Entry point: `OrcaSlicer/Source Files/OrcaSlicer.cpp`: print->process();

There are four processes that call `print->process()` action:

- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::call_process()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_fff()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_sla()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::CLI_run()`

We are interested in the FFF branch

#### `libslic3r_gui > GUI > BackgroundSlicingProcess.cpp > void BackgroundSlicingProcess::process_fff()`:

- assert(m_print == m_fff_print);
- <mark>GCodeProcessorResult *m_gcode_result->reset();</mark>

## <mark>PrintBase *m_print->process();</mark> ➡️ libslic3r > Print.cpp > void Print::process(...):

- PrintObject *obj =  m_objects[index];
- `obj->make_perimeters();` ➡️ PrintObject.cpp > void PrintObject::make_perimeters()
   - 🔴 this->slice(); ➡️ PrintObjectSlice.cpp > void PrintObject::slice()
      - this->clear_layers();
      - this->slice_volumes(); ➡️ PrintObjectSlice.cpp > void PrintObject::slice_volumes()
         - ❇️ __this->find_nonplanar_surfaces();__ ➡️ PrintObjectSlice.cpp > void PrintObject::find_nonplanar_surfaces()
            - NonplanarSurface nf = NonplanarSurface(facets);
            - m_nonplanar_surfaces = nf.group_surfaces();
            - (*it).check_max_printing_height
            - (*it).check_surface_area()
            - check_nonplanar_collisions((*it)
         - ❇️ __this->make_slices();__ ➡️ PrintObjectSlice.cpp > void PrintObject::make_slices()
            - layer->make_slices(); ➡️ Layer.cpp > void Layer::make_slices()
         - ❓layer->make_slices(); ➡️ Layer.cpp > void Layer::make_slices()
      - this->_transform_hole_to_polyholes();
      - this->lslices_were_updated(); ➡️ PrintObject::lslices_were_updated()
   - ❇️ __this->detect_nonplanar_surfaces();__ ➡️ __PrintObject.cpp > void PrintObject::detect_nonplanar_surfaces()__
   - FOR all layers DO: LayerPtrs m_layers[layer_idx]->make_perimeters(); ➡️ Layer.cpp > void Layer::make_perimeters()
   - this->set_done(posPerimeters);
- `obj->infill();` ➡️ PrintObject.cpp > void PrintObject::infill()
   - this->prepare_infill();
      - 🔴 __this->detect_surfaces_type(); -- a big changes__
      - ❇️ __PrintObject::project_nonplanar_surfaces()__
         - ❇️ __layerm->project_nonplanar_surfaces();__
            - FOR all perimeters DO: this->project_nonplanar_extrusion(collection);
            - FOR all fills DO: this->project_nonplanar_extrusion(collection);
   - FOR all layers DO: m_layers[layer_idx]->make_fills(...)
   - ❇️ __this->project_nonplanar_surfaces();__ ➡️ __PrintObject.cpp > void PrintObject::project_nonplanar_surfaces()__
   - this->set_done(posInfill);
- `obj->ironing();`
- `obj->generate_support_material();`
- `obj->detect_overhangs_for_lift();`
- `obj->estimate_curled_extrusions();`

## <mark>Print *m_fff_print->export_gcode(...)</mark> ➡️ libslic3r > Print.cpp > std::string Print::export_gcode(...):

- GCode gcode;
- gcode.do_export(...); ➡️ GCode.cpp -> void GCode::do_export(...)
   - this->_do_export(*print, file, thumbnail_cb);
   - Also a place to keep an eye on it: `namespace DoExport {...} // free functions called by GCode::_do_export()`
      - 🔴 this->process_layers(...) // depending on sequential or non-sequential mode
      - > We should understand which mode to modify, or create our own non-planar branch. Can non-planar be applied for multiple objects and the same time (non-sequential mode)? Probably not. So let's consider now the sequential mode as a base. Or we can also use non-sequential mode but assuming we hav only one object.

__Sequential:__ 

**ORCA:** this->process_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file, prime_extruder);
- this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx, prime_extruder);

**EINSTEIN:** this->process_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file);
- this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx);

__Non-Sequential:__ 

**ORCA:** this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
- this->process_layer(print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, size_t(-1));

**EINSTEIN:** this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
- this->process_layer(print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, size_t(-1));

---

__Sequential:__ 

**ORCA:** this->process_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file, prime_extruder);
- this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx, prime_extruder);

**EINSTEIN:** this->process_layers(print, tool_ordering, collect_layers_to_print(object), *print_object_instance_sequential_active - object.instances().data(), file);
- this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx);

- (we should use this one) 👍  this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx, prime_extruder);
   - this->process_layer(print, { std::move(layer) }, tool_ordering.tools_for_layer(layer.print_z()), &layer == &layers_to_print.back(), nullptr, single_object_idx, prime_extruder);
      - LayerResult   result { {}, layer.id(), false, last_layer };
      - std::string gcode;
      - gcode += this->change_layer(print_z);  // this will increase m_layer_index
      - // AP: NB! here // Group extrusions by an extruder, then by an object, an island and a region.  
      - LayerToPrint &layer_to_print
SupportLayer &support_layer = *layer_to_print.support_layer
PrintObject& object = *layer_to_print.original_object
🔴 (Where are they hiding now?) __ExtrusionRole role__ = support_layer.support_fills.role();
Layer &layer = *layer_to_print.object_layer
for (size_t region_id = 0; region_id < layer.regions().size(); ++ region_id)
   - LayerRegion *layerm = layer.regions()[region_id];
   - PrintRegion &region = print.get_print_region(layerm->region().print_region_id());
   - for (const ObjectByExtruder::Island::Region::Type entity_type : { ObjectByExtruder::Island::Region::INFILL, ObjectByExtruder::Island::Region::PERIMETERS }) {for (const ExtrusionEntity *ee : (entity_type == ObjectByExtruder::Island::Region::INFILL) ? layerm->fills.entities : layerm->perimeters.entities)
   - LayerToPrint &layer_to_print = layers[instance_to_print.layer_id];
   - __for (const ExtrusionEntity* ee : print.m_supportBrimMap.at(instance_to_print.print_object.id()).entities) {gcode += this->extrude_entity(*ee, "brim", m_config.support_speed.value);}__
   - gcode += this->extrude_perimeters(...)
   - gcode += this->extrude_infill(...)
   - gcode += this->extrude_infill(print,by_region_specific, true); // ironing
   - result.gcode = std::move(gcode);
   - return result;


__Non-Sequential:__ 

**ORCA:** this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
- this->process_layer(print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, size_t(-1));

**EINSTEIN:** this->process_layers(print, tool_ordering, print_object_instances_ordering, layers_to_print, file);
- this->process_layer(print, layer.second, layer_tools, &layer == &layers_to_print.back(), &print_object_instances_ordering, size_t(-1));



# Shaders 🖼️ 

The pipeline responsible for spawning and rendering loaded STL models is:

- __`OrcaSlicer/libslic3r_gui/GUI/GLCanvas3D.cpp`__ ➡️ 
- `void GLCanvas3D::render(bool only_init){...}` ➡️
- `void GLCanvas3D::_render_objects(GLVolumeCollection::ERenderType type, bool with_outline)` ➡️
- `GLShaderProgram* shader = wxGetApp().get_shader("gouraud");` ➡️
- __`OrcaSlicer/resources/shaders/110/gouraud.vs`__ and __`.../gouraud.fs`__ ([Gouraud](https://en.wikipedia.org/wiki/Gouraud_shading) vertext and fragment shaders).

The `GLCanvas3D::render` method calls one of the `_render_objects(...)` functions. These functions, in turn, call shaders to render the loaded STL models (object).

<img height="500" src="https://github.com/user-attachments/assets/2ab1ddfa-c729-41e1-8cfb-2387fe692662" />

NB❗: May actually be better to "downgrade" the default shader for better non-planar visibility. A "flat" shader is available among Orca's default shaders.

| Flat shading comparison  | Orca's default shaders |
| ------------- | ------------- |
| <img height="200" src="https://github.com/user-attachments/assets/28de074c-4c53-4728-a21b-18a9b1e069b1" />  | <img height="200" src="https://github.com/user-attachments/assets/4a297c46-2c5b-4e87-a21a-26b6825e49a7" /> |



---




Our goal is to find non-planar slicing examples that are easy to implement directly in PrusaSlicer. Although we know about other non-planar solutions—like Python G-code post-processors and tools that generate G-code from math functions instead of STL files—we are specifically focused on PrusaSlicer forks or add-ons.

## Here is the main direction:

- **Slic3r** -> [Zip-o-mat](https://github.com/Zip-o-mat/Slic3r/tree/nonplanar) ([video](https://www.youtube.com/watch?v=km1lvuva5mI), fork, 143 commints, 4 y. ago) -> [Slic3r_NonPlanar_Slicing](https://github.com/DrEricEbert/Slic3r_NonPlanar_Slicing) (fork, 8 commits, 7 y. ago) ->
- -> **PrusaSlicer** -> <mark>[EiNSTeiN](https://github.com/EiNSTeiN-/PrusaSlicer)</mark> (fork, 5 commits, 2 y. ago) -> [teachingtechYT/PrusaSlicer](https://github.com/teachingtechYT) (fork, all 5 commits are just yml files, 2 y. ago, NB*)

*NB: https://forum.prusa3d.com/forum/prusaslicer/prusa-slicer-non-planar/, https://github.com/teachingtechYT/PrusaSlicer/releases


The EiNSTeiN- fork, in essence, is a port of the foundational Slic3r non-planar algorithms, which are written in C++ within the libslic3r component, onto a more recent version of the PrusaSlicer source code. The main conceptual changes:

1. Algorithmic Change: 2D Slicing to 3D Toolpaths
   - Surface Detection (algorithm to identify regions of the model that are suitable for non-planar printing)
   - Contour Following (new perimeters and infill boundaries)
   - Toolpath Projection (infill lines, perimeter segments are projected onto the identified non-planar surface geometry)
2. Collision Avoidance Logic
   - Extruder Geometric Model Integration
   - Collision Test
   - New Variables (Maximum Nonplanar Angle and Maximum Nonplanar Height)
3. Configuration and G-code Output
   - New Configuration Variables in GUI
   - G-code Generation Adjustments (Z-coordinate is constantly changing, resulting in much larger G-code files)


---


### Dedicated Slicers

- [curvislicer](https://github.com/mfx-inria/curvislicer) (IceSL code, inria, 7 mo. ago)


### Post-processing scripts

 - Method by Michael Wüthrich @Zurich University of Applied Sciences ([paper'2024](https://www.mdpi.com/2504-4494/8/6/270), [code](https://github.com/RotBotSlicer/Nonplanar_Slicing), [video](https://www.youtube.com/watch?v=VwKHgLqRezk))

>Final GCode is created through transforming a .stl part to get a flat surface, slicing this transformed .stl and scale the planar Gcode in relation to the surface from the original part. With this algorithm, you get a GCode with different scaled layer heights throughout the same layer. Final GCode is created through turnig the part upside down, slice the part and pull the GCode to the buildplate, so that the original shape is recreated.

- [Bending script by CNC Kitchen](https://www.cnckitchen.com/blog/non-planar-3d-printing-by-bending-g-code)

>A python script which post-processes gcode after initial slicing. It bends parsed gcode along 2D curved line.

 
---


### Papers:

- [Gabriele Maria Fortunato'2023](https://www.sciencedirect.com/science/article/pii/S2214860423001549)
- [Daniel Ahlers'2018](https://tams.informatik.uni-hamburg.de/publications/2018/MSc_Daniel_Ahlers.pdf)


# Orca

Built an Xcode project for [OrcaSlicer](https://github.com/SoftFever/OrcaSlicer/wiki/How-to-build#macos-64-bit)

<img height="200" alt="Image" src="https://github.com/user-attachments/assets/3c26bd34-447f-4f5d-b54b-c73952f71ebe" />

Let's consider the normal slicing process.

Entry point: `OrcaSlicer/Source Files/OrcaSlicer.cpp`: print->process(); -- I am not sure if it is the right one

There are four processes that call `print->process()` action:

- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::call_process()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_fff()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_sla()`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::CLI_run()`

We are interested in the FFF branch

[PrintBase](doc://com.apple.documentation/q1h0a3) * m_print;


`libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_fff()`:

- `PrintBase *m_print->process(); -> libslic3r>Print.cpp>Print::process(...)`
- `libslic3r_gui>GUI>BackgroundSlicingProcess.cpp>BackgroundSlicingProcess::process_fff() -> m_fff_print->export_gcode(...)`