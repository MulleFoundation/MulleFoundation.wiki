A startup library is used to bootstrap the Foundation and the runtime. You start by creating a 
regular library project:

```
mulle-sde init -m foundation/objc-developer Foo-startup
```

## Add your library, remove defaults one

```
mulle-sde dependency remove Foundation
mulle-sde dependency add --objc --github my-github Foo
```

## Customize CMakeLists.txt

Add these lines atop `if( LINK_PHASE)`:
 
```
if( BUILD_SHARED_LIBS)
   message( FATAL_ERROR "Startup library must be built static")
endif()

# this is an option
set( CREATE_OBJC_LOADER_INC OFF)
```

Add this line behind the `endif()` of `if( LINK_PHASE)`:

```
unset( STARTUP_LIBRARY_NAME)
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

## Remove headers from project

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
# during \`mulle-sde update\`. Don't edit those files. They are
# overwritten frequently.
#
# === MULLE-SDE START ===

include( _Headers)

# === MULLE-SDE END ===
#

#
# You can put more source and resource file definitions here.
#
EOF
```

## Remove useless files

```
rm src/*-standalone.m src/*.inc src/MulleObjCLoader+*
```


## Create the startup file

Look into the `MulleFoundation-startup` project and copy the source file from there. It will look
like this:

```
#define _GNU_SOURCE

#import <MulleFoundation/MulleFoundation.h>

#import <MulleFoundation/private/mulle-foundation-startup-private.inc>


static void   bang( struct _mulle_objc_universe *universe,
                    struct mulle_allocator *allocator,
                    void *userinfo)
{
   struct _mulle_objc_universeconfiguration   config;

   memcpy( &config,
           mulle_objc_global_get_default_universeconfiguration(),
           sizeof( config));

   MulleFoundationBang( universe, allocator, &config);
}
```

Depending on your needs you can edit the config there and keep the rest intact. Or you can call your own
`FooBang` routine, that in turn will probably call `MulleFoundationBang` eventually.
