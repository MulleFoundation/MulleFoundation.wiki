Basically the same as defined in [MulleObjC](https://github.com/mulle-objc/MulleObjC/wiki/File-and-symbol-naming-scheme) with these differences:

## Symbol

### Name

Classes and Protocols that do not exist in Apple Foundation are prefixed with "MF" for MulleFoundation. C structs and functions are prefixed with "mulle_foundation_" instead of "mulle_objc_".

Private Classes are privatized throught their header only, there is no "_" prefix for private classes.
