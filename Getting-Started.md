# Installation

IXM is currently intended to be installed via the [FetchContent][1] CMake
Module. If using a custom fork of IXM (we can't stop you, but please don't),
pass `-DFETCHCONTENT_SOURCE_DIR_ixm=<path/to/ixm/directory>` to CMake when
configuring your project. Code should stay the same.

If using CMake 3.14 or greater, place the following at the top of your root
`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.14)
include(FetchContent)
FetchContent_Declare(ixm URL https://hub.aliasa.io/slurps-mad-rips/ixm)
FetchContent_MakeAvailable(ixm)
```

If using CMake 3.13, use the following snippet:

```cmake
cmake_minimum_required(VERSION 3.13)
include(FetchContent)
FetchContent_Declare(ixm URL https://hub.aliasa.io/slurps-mad-rips/ixm)
FetchContent_GetProperties(ixm)
if (NOT ixm_POPULATED)
  FetchContent_Populate(ixm)
  add_subdirectory(${ixm_SOURCE_DIR} ${ixm_BINARY_DIR})
endif()
```

:warning: IXM 1.0 will most likely use 3.14 as the minimum target. We will need
a compelling reason to support 3.13 at the 1.0 release.

# Bootstrapping CMake

While not all platforms supply a modern version of CMake, they do typically
provide a recent version of Python 3.5+ and Pip. If this is available on your
system, run the following commands (where `<pip-command>` is the apprioriate
level of permissions (such as root) and the correct `pip` command for your
python installation

```bash
<pip-command> install --upgrade cmake ninja setuptools pip
```

This will instal the minimum set of modern CMake tools needed for you to use
IXM. After this, just make sure these versions of `cmake` and `ninja` are on
your system `PATH` environment variable.

:information_source: This approach to installation can also be used with
Python's virtual environments.

## Build Tool

IXM recommends `ninja`, though it *should* work with any [Makefile][2] based
generator. Secondary generators, suchas CodeLite, Sublime Text 2, etc. should
not affect the output of CMake, however some information such as project
foldersmay be inaccurate.

IXM heavily relies on the `file(GLOB|GLOB_RECURSE [CONFIGURE_DEPENDS])`
behavior, and this makes it possible for there to be an inaccurate build when
using Visual Studio or XCode. There is no way to turn off this support, and
thusmakes IXM unsuitable if you will be adding or removing files on a regular
basis. While the authors of CMake recommend against it, the ability to glob
files in practice has been more than useful and it is recommended by the author
of IXM as a workflow improvement for projects in their early stages of
operation.

## RHEL

Redhat and Redhat based systems, such as CentOS, do not come with a new python
by default. However, thanks to an official SCL collection, one can install
Python 3.6 and later. To use IXM on these platforms, perform the following
operations:

```bash
yum install rh-python36
scl enable rh-python36 bash
python3 -m pip install --upgrade setuptools pip cmake ninja
```

If this does not work, the CMake `.bin` script is binary safe on RHEL based
systems and can be installed without issue. # Usage

[1]: https://cmake.org/cmake/help/latest/module/FetchContent.html
[2]: https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#makefile-generators
