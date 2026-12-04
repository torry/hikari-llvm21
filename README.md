# Hikari-LLVM21

An LLVM obfuscator ported from [Aethereux/Hikari-LLVM19](https://github.com/Aethereux/Hikari-LLVM19), with the underlying LLVM upgraded to the **21.1.0** branch.

## Overview

This project originates from [Aethereux/Hikari-LLVM19](https://github.com/Aethereux/Hikari-LLVM19), which itself is a HikariObfuscator adaptation targeting LLVM 19–20. On top of that, this repository does the following:

- **Retains** the Hikari obfuscation passes and their integration from the original project;
- **Upgrades** the LLVM core to the **21.1.0** branch of [llvm/llvm-project](https://github.com/llvm/llvm-project);
- Adjusts the obfuscation passes and related build configuration affected by LLVM API changes.

> **Note**: The usage and build process of the Hikari obfuscator remain consistent with the original project. This document focuses on the upgrade differences and reference entry points.

## Relationship to Upstream

| Project | Description |
|---------|-------------|
| [Aethereux/Hikari-LLVM19](https://github.com/Aethereux/Hikari-LLVM19) | Direct source of this project; provides Hikari obfuscation passes and LLVM 19–20 integration |
| [HikariObfuscator/Hikari/wiki](https://github.com/HikariObfuscator/Hikari/wiki) | Official documentation and pass descriptions for the Hikari obfuscator |
| [llvm/llvm-project](https://github.com/llvm/llvm-project) | Official LLVM repository; the LLVM portion here is upgraded to the `21.1.0` branch |

## Building

The build process is the same as [Aethereux/Hikari-LLVM19](https://github.com/Aethereux/Hikari-LLVM19). Please refer to the original repository's build instructions.
