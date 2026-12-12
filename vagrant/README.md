# Vagrant Fedora VM Installation

These are the installation and startup steps for the Fedora VM configured in `Vagrantfile` (QEMU provider). The VM uses 2 CPUs, 4 GB RAM, forwards port 8000, and provisions `curl`, `git`, and development tools.

On macOS, install the prerequisites:

```sh
brew install --cask vagrant
brew install qemu
vagrant plugin install vagrant-qemu
```

On Linux, install Vagrant and QEMU using your distribution's package manager, then install the `vagrant-qemu` plugin.

From this directory, start the VM:

```sh
vagrant up
```
