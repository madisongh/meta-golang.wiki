The primary goal for the meta-golang layer is to establish a reasonable working compromise between the needs of OE users and the needs of Go users, so that Go packages and applications can be built into embedded systems.

# Go toolchain changes
While Go already supports cross-compilation, the **go** build tool implements its cross-build environment in a way that does not mesh well with the OE build environment.  A small number of patches are applied to the Go sources to make it fit into OE builds, and support uses like SDK generation.

## Explicit dependencies
The **go get** command, which is normally used by Go developers, automatically attempts to resolve package dependencies, downloading whatever code is necessary to complete the build.  Since OE users typically need to exert control over the versions of all packages included in their builds, the bbclass in this layer _never_ uses **go get**, and expects recipes to enumerate all dependencies using the DEPENDS variable.

This can make integration of Go applications more complicated, since recipes need to exist for every Go package included in a build.  Fortunately, most recipes for Go packages are easy to create, requiring only a few lines.

## Read-only GOROOT
While the normal **go** tool will automatically update packages in GOROOT, that feature is disabled for OE builds using this layer, to make builds reproducible.

## Tool vs. target GOROOT
The normal **go** build tool assumes that the tools it uses (compiler, linker, etc.) reside in the same GOROOT as the target packages being built.   The recipes in this layer provide a way to override that behavior, so the GOROOT for the tools can be different form the target GOROOT.

This patch to Go was needed because OE requires separation between the native and target build roots.

# AUTOREV as default
OE recipes normally fix on specific versions of packages, while Go standard practice is to always use the latest version of an available package.  The recipes in this layer (other than those for the toolchain and runtime) used to be more Go-like, using ```SRCREV = "${AUTOREV}"``` to "float" the versions of packages.  Starting with the morty branch, the number of package recipes included in the layer has been reduced to just the recipes for the golang.org/x packages, and those have fixed SRCREVs on the release branches (but are floating on master).