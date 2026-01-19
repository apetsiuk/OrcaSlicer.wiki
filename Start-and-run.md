```cpp
// Open as application:
open build/arm64/OrcaSlicer/OrcaSlicer.app
// Open the Xcode project:
open build/arm64/OrcaSlicer.xcodeproj
```

## Debugging in Xcode

To build and debug directly in Xcode:

1. Open the Xcode project:

`open build/arm64/OrcaSlicer.xcodeproj`

2. In the menu bar:

- Product > Scheme > OrcaSlicer
- Product > Scheme > Edit Scheme...
   - Under Run > Info, set Build Configuration to RelWithDebInfo
   - Under Run > Options, uncheck Allow debugging when browsing versions
- Product > Run


If CMAKE is not visible, may be helpful: [1](https://github.com/OrcaSlicer/OrcaSlicer/issues/4920).