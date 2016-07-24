In most cases, the recipe for a Go package or application can fairly small, just a handful of lines.  A basic template to follow is:

```
DESCRIPTION = "Description of package or app"
LICENSE = "license-type"

GO_SRCROOT = "github.com/user/repository"
SRC_URI = "git://${GO_SRCROOT}"
SRCREV = "${AUTOREV}"
PV = "1.0+git${SRCPV}"

DEPENDS = "<enumerate dependencies here"

inherit golang
```

# Specify GO_SRCROOT, not S
The tasks in **golang.bbclass** structure the per-package build directories with the layout required by the **go** tool, so the sources are always placed under ```${WORKDIR}/go/src```, and that location is what the bbclass uses as the value of the S variable.  The GOPATH variable gets set to ```${WORKDIR}/go``` when the **go** tools is invoked.

Instead of setting the S variable, as you would normally do in an OE recipe, your recipe must set GO_SRCROOT to be the directory path under ```$GOPATH/src``` where the Go package is located during the build.  This is typically the same as the Go import path, and is also usually the location of the source code repository (starting with the domain name of the repository location).

# Go-specific variable settings
The following variables are specific to Go packages:

## GOBUILDFLAGS
This variable defaults to ```"-x -v"``` to have all executed commands and all package names logged to the compilation log file.  You can override or append to this variable to customize the compilation of the package, such as to set Go build tags.

## GO_BUILD_SHLIBS
This variable currently defaults to ```"0"```, and causes all packages to be built for static linking, rather than as shared libraries.  Shared library support in Go is still under development, but if you want to experiment, and are targeting an architecture for which the toolchain supports shared library builds, you can try setting this to ```"1"``` instead.

## GO_PARALLEL_BUILD
By default, this variable tracks the value of PARALLEL_MAKE, controlling the ```-p``` option passed to the ***go*** build tool.

## CGO_ENABLED
If your Go package uses **cgo**, you should set CGO_ENABLED to ```"1"``` in your recipe.

# Package test support
Go has built-in facilities for writing package tests, so the bbclass will automatically build package tests and generate ptest packages if you have ptests enabled in your DISTRO_FEATURES.

If you want to disable the creation of ptests, just set ```PTEST_ENABLED = "0"``` in your recipe.

## GOTPTESTBUILDFLAGS
This variable is passed to the **go test** command when compiling package tests.  The default is ```"${GOBUILDFLAGS} -c"```, so tests are only compiled and linked, not executed, during the build.

## GOPTESTFLAGS
This variable is included in the script generated to run package tests on the target.  Default value is ```-test.v```, for verbose test output.