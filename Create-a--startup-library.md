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

