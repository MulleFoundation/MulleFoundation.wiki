A startup library is used to bootstrap the Foundation and the runtime. You start by creating a 
regular library project:

```
mulle-sde init -m foundation/objc-developer Foo-startup
```

## Reduce patternfiles to match -startup.m as regular source

Technically you don't need to postfix your startup file, with `-startup.m`, so 
this could be redundant. But in case you do:

```
mulle-sde patternfile remove 80-source--private-headers
mulle-sde patternfile remove 80-source--foundation-headers
mulle-sde patternfile remove 80-source--stage2-sources
mulle-sde patternfile remove 80-source--standalone-sources
mulle-sde patternfile remove 80-source--startup-sources
```
## Remove headers from project (if any)

And suppress generation of new ones

```
rm src/*.h
mulle-sde environment --global set MULLE_SOURCETREE_TO_C_RUN NO
```

Also edit `cmake/Headers.cmake` to remove custom code:

```
cat <<EOF > cmake/Headers.cmake
#
# The following includes include definitions generated
# during `mulle-sde update`. Don't edit those files. They are
# overwritten frequently.
#
# === MULLE-SDE START ===

include( _Headers)

# === MULLE-SDE END ===
#

#
# You can put more source and resource file definitions here.
#
```

## Customize CMakeLists.txt

Add these lines atop `if( LINK_PHASE)`:
 
```
if( BUILD_SHARED_LIBS)
   message( FATAL_ERROR "Startup library must be built static")
endif()

unset( STARTUP_LIBRARY_NAME)

# this is an option
set( CREATE_OBJC_LOADER_INC OFF)

```
