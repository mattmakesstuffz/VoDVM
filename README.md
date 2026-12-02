# vodvm OS (`vodvm(1).iso`)

A lightweight (~3 MB) 64-bit terminal-based Linux operating system powered by BusyBox, featuring built-in internet connectivity and terminal web browsing.

## Features
- **Ultra-lightweight:** ~3 MB bootable 64-bit ISO image
- **BusyBox Userland:** Fast, minimal Unix utilities in a terminal environment
- **Networking & Web Browsing:** Configured for internet access with built-in CLI browsing

## Usage
Once booted into the terminal, browse any webpage using:

```sh
browse example.com
```

## Quick Start (Boot in VirtualBox)
1. Open **VirtualBox** and click **New**.
2. Name the VM `vodvm`, set **Type** to `Linux`, and **Version** to `Other Linux (64-bit)`.
3. Allocate **128 MB – 256 MB** of RAM and choose **Do not add a virtual hard disk**.
4. Open the VM's **Settings > Storage**, select the empty optical drive, and attach `vodvm(1).iso`.
5. Under **Settings > Network**, ensure **Adapter 1** is enabled and attached to **NAT** (or **Bridged Adapter**) for internet access.
6. Click **Start** to boot into the terminal.
