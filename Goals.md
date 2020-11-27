## Project Statement

The `virtual` project is intended to provide a single tool that will make running Linux Virtual Machines in a macOS native way much more accessible to the average developer. The tool should provide a means to execute meaningful functions both as a human and a machine interface.

## High-Level Goals

- Provide all the features possible of the [Virtualization.framework](https://developer.apple.com/documentation/virtualization) in a single tool.
- Allow any other program to access the Virtualization.framework functions without the need to call directly into the macOS API.
- Provide a friendly method to launch a Virtual Machine that runs a particular Linux distribution.
