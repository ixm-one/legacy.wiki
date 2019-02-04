# Overview

IXM is a CMake library that abstracts away a majority of the common operations
CMake requires all users to perform as a project grows. Each of the modules
found in IXM abstract away the *common* complexity of the following actions a
build might need to perform. 

A small list of features that IXM can provide include:

 * Precompiled Header and Unity Build support
 * Easier time finding libraries and programs
 * Acquiring remote dependencies at configure time
 * Extensible custom code generator support

And much much more. Read [Getting Started](Getting-Started) for information on
how to install IXM as a dependency in your project.

Additionally, check out the [API](API) for detailed information on each part
of the public commands and properties provided by IXM.

To see what is currently blocking the 1.0 Release for IXM, see the
[Roadmap](slurps-mad-rips/ixm/projects/1)
