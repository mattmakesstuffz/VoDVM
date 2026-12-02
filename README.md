# vodvm OS (`vodvm(1).iso`)

A lightweight (~3 MB) terminal-based Linux operating system powered by BusyBox, featuring built-in internet connectivity and terminal web browsing.

## Features
- **Ultra-lightweight:** ~3 MB bootable ISO image
- **BusyBox Userland:** Fast, minimal Unix utilities in a terminal environment
- **Networking & Web Browsing:** Configured for internet access and browsing directly from the CLI

## Quick Start (Boot in QEMU)
You can test `vodvm(1).iso` immediately on Linux using QEMU with user-mode networking enabled:

```bash
qemu-system-x86_64 -cdrom "vodvm(1).iso" -m 256M -nic user
```
