# Overview

The core command API for IXM can be broken down into the following modules:

 * [Layout](Layout)
 * [Check](Check)
 * [Fetch](Fetch)
 * [Find](Find)

IXM also provides overrides for additional functionality for the following
commands:

 * `project(LAYOUT)`
 * `add_executable([GUI|CONSOLE|SERVICE])`

All of these are automatically imported when IXM is added via
`add_subdirectory()`. Special care has been taken to make sure each override of
builtin CMake functions still acts correctly when used with existing function
signatures.

Please *do not* override IXM's overridden commands. They will break as CMake
only permits calling the *previously defined* command, and it does not support
chaining of operations.

Lastly, while the above commands are provided, there are additional
supplementary commands provided by IXM.
