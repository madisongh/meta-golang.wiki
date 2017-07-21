To add Go support to an SDK built with this layer, you need to:
* add the cross-canadian build of the toolchain to the host side of the SDK, and
* add the runtime and runtime-dev packages to the target side of the SDK.

The easiest way to do this is with `bbappend` files for the two packagegroups included by default in every SDK build.  See these examples:
* [packagegroup-cross-canadian.bbappend](https://github.com/madisongh/test-distro/blob/master/layers/meta-testdistro/recipes-core/packagegroups/packagegroup-cross-canadian.bbappend)
* [packagegroup-core-standalone-sdk-target.bbappend](https://github.com/madisongh/test-distro/blob/master/layers/meta-testdistro/recipes-core/packagegroups/packagegroup-core-standalone-sdk-target.bbappend)
