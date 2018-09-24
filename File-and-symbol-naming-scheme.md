Basically the same as defined in [MulleObjC](https://github.com/mulle-objc/MulleObjC/wiki/File-and-symbol-naming-scheme) with these differences:

## Symbol

### Name

Classes and Protocols that do not exist in Apple Foundation are prefixed with "MF" for MulleFoundation. C structs and functions are prefixed with "mulle_foundation_" instead of "mulle_objc_".

Private Classes are privatized through their header only, there is no "_" prefix for private classes.
Why ? Because the "non-portable" part is already conveyed through "MF". 

For classes that are not documented and might go away, choose a different prefix or suffix. Like "MFP" or "MF_" .

### File

The "_" prefix is now solely to be used for generated headers and sources.

