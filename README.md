# The Fedora Atomic Seed Images

Bootable container images that represent a stream of software updates
that are tested and can be used as inputs for layered container builds
to easily create many different Operating system variants.

## Building

To build locally simply run:

```
podman build --security-opt=label=disable --cap-add=all \
    --device /dev/fuse -t localhost/fedora-atomic-seed:latest .
```

# Testing with `bcvk`

`bcvk` drives `bootc install` by booting the image, SSHing in over QEMU port
forwarding, and running the install in the guest. That means it is Linux-only:
it needs QEMU/KVM, `virtiofsd` and `libvirtd` on the host. On macOS use
[`podman-bootc`](https://github.com/containers/podman-bootc/) instead — bcvk
does not support it.

```
sudo dnf install -y bcvk
sudo systemctl enable --now libvirtd
bcvk libvirt run --name seed localhost/fedora-atomic-seed:latest
bcvk libvirt ssh seed
```

The image declares `root-fs-type = "xfs"` in `/usr/lib/bootc/install/05-seed.toml`,
so `--filesystem` is optional. Pass it only to override, for example
`--filesystem btrfs`.

If the VM boots but `bcvk` times out after 240s, check the guest got a DHCP
lease: without a network manager the guest never gets an address, so QEMU's
port forwarding accepts the connection and then hangs at banner exchange.
This image enables `NetworkManager` and `sshd` for that reason.

To then delete the running VM and the disk image:

```
bcvk libvirt rm seed --force
bcvk libvirt base-disks prune
```

# Testing with Image Builder + Libvirt

`image-builder` CLI runs as root so you either need to have ran the container build as `sudo` above or
get the container into the `root` user's container storage via:

```
podman save localhost/fedora-atomic-seed:latest | sudo podman load
```

To build a disk image using `image-builder` CLI:

```
sudo dnf install -y image-builder
sudo image-builder build                            \
    --output-dir ./output --output-name disk        \
    --bootc-ref localhost/fedora-atomic-seed:latest \
    --bootc-default-fs xfs qcow2
```

`--bootc-default-fs` is optional: the image declares `xfs` in
`/usr/lib/bootc/install/05-seed.toml`, and image-builder picks that up when the
flag is omitted.

This will output something like:

```
Image build successful: output/disk.qcow2
```

To launch with libvirt and embed an SSH key for `root` user:

```
KEY_B64=$(base64 -w0 < /path/to/sshkey.pub)
virt-install --import --name seed --ram=1024                \
    --osinfo detect=on,require=off --autoconsole=text       \
    --boot=uefi,bootmenu.enable=on,bios.useserial=on        \
    --network bridge=virbr0,model=virtio                    \
    --disk=size=20,backing_store="${PWD}/output/disk.qcow2" \
    --qemu-commandline="-smbios type=11,value=io.systemd.credential.binary:ssh.authorized_keys.root=${KEY_B64}"
```

To detect the IP address assigned to the instance:

```
virsh domifaddr seed  --full --source=arp
```

Then connect via SSH:

```
ssh root@192.168.122.132
```
