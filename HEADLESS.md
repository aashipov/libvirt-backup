# Headless Linux

Configure [Libvirt NSS module](https://libvirt.org/nss.html) or VM MAC to static IP via DHCP assignment (`virsh net-edit default`) first

# cloud-init flavor (TL;DR 1)

Rapid deployment from a cloud-init prototype

Credentials `admin/admin`

```sh
testbed-builder.sh
```

Follow script instructions

# Debian 12 desktop 'golden image' (TL;DR 2)

Opinionated headful/headless [desktop](https://github.com/aashipov/vm-images/tree/main/kiwi-ng/debian12/xfs/desktop) is available as qcow2, ova, vmdk in [desktop* Releases](https://github.com/aashipov/vm-images/releases).

Credentials `admin/admin`, `root/root`.

Point `.env` `DEBIAN_XFS_SRC_URL` to the qcow2 from the latest Release, issue `testbed-builder.sh debianxfs` from console & follow instructions.

# Long read

Debian is fast, stable and open-licensed, makes a good Operating System for production virtualization host & guests. Ubuntu is slower, doesn't handle updates well. From local development prospective `Archlinux` looks way simpler

`cloud` kernel presents major limitations (e.g., modules missing for L2TP VPN)

Recent GNOME & KDE versions advertize RDP support, but require a headful set-up. So does [lamco-rdp-server](https://github.com/lamco-admin/lamco-rdp-server) for wlroots-driven compositors like sway or labwc

[xrdp](https://github.com/neutrinolabs/xrdp) with [xorgxrdp](https://github.com/neutrinolabs/xorgxrdp) have been around for decades, are compatible to the majority of Window Managers and some of Desktop Environments (Xfce, KDE, Trinity, MATE).

`Openbox`, a stacking Window Manager (LXDE/LXQt WM, capable to replace KDE, Xfce default WM), `Dmenu` a dynamic menu, `Thunar`, an Xfce file manager, `xfce4-terminal` terminal emulator do provide basic facilities for both headful (`startx` from VM's TTY) and headless (`xrdp` with `xorgxrdp`) user experience (`mini-VDI`).

## Host Requirements

- Virtualization-capable CPU
- 16+ GiB RAM
- 100+ GiB disk
- Linux host: libvirt ≥ 7.2.0, QEMU ≥ 5.0, virt-manager or VirtualBox
- Windows host: Windows 10 (Windows/Hyper-V Server 2016 Evaluation) or newer; Hyper-V with nested virtualization enabled (`Set-VMProcessor -VMName <VMName> -ExposeVirtualizationExtensions $true`)
- FreeBSD host with bhyve
- Linux host, Windows 10/Server 2019+ guest, rather a headless Linux than WSL: `virsh edit <vmname>`:

```xml
<cpu mode='host-passthrough' check='none'>
  <feature policy='require' name='vmx'/>  <!-- Use 'svm' if your host is AMD -->
  <feature policy='disable' name='hypervisor'/>
</cpu>
```

> [!NOTE]
> RedHat, Inc recommend [XFS-backed storage](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_file_systems/overview-of-available-file-systems), which is faster and can only grow. `ext4` can also shrink.
> For `docker` compatibility `xfs` must be formatted as per `sudo mkfs.xfs -n ftype=1 /dev/sdX`

## Prototype image (Linux host)

Favor [Debian installer](https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/), as [Live](https://www.debian.org/CD/live/) images bring a lot of packages irrelevant for this project, but necessary for a headful session. No X Window System or Wayland can run `cloud-init` deployed instance though.

Create a disk

```sh
qemu-img create -f qcow2 -o compression_type=zstd debian.qcow2 32G
```

Create a VM, 4G memory, attach the disk as VirtIO, attach DVD ISO, follow the installer (e.g., pick a package manager network mirror; install SSH server & standard system utilities)

## Prototype image (Windows host)

Generation 1 VM, dynamic memory off, same as above

## Linux guest installation & setup

### Packages

Debian comes with no `sudo`, so use `su -` for the first steps.

Enable package manager mirror, if not done before. Examples for Bookworm (12) and Trixie (13):

```sh
cat << 'EOF' > /etc/apt/sources.list
deb https://deb.debian.org/debian bookworm main
deb https://deb.debian.org/debian bookworm-updates main
deb https://security.debian.org/debian-security bookworm-security main
EOF
```

```sh
cat << 'EOF' > /etc/apt/sources.list.d/debian.sources
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
```

Ubuntu only:

```sh
snap remove lxd
apt remove snapd cloud-init modemmanager
systemctl disable dbus
```

Debian & Ubuntu:

```sh
apt-get update && apt-get -y upgrade
apt-get install -y cron git rsync acl sudo qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils cockpit cockpit-machines tree curl mc
apt-get install -y virt-manager weston winpr3-utils xrdp xorgxrdp openbox chromium firefox-esr thunar xfce4-terminal xfce4-taskmanager mousepad gvfs gvfs-backends
apt clean && apt autoremove
systemctl enable --now cron
```

> [!NOTE]
> RHEL-descendant dependencies:
> `sudo dnf install -y cronie git rsync acl sudo qemu-kvm libvirt virt-install cockpit cockpit-machines mc tree curl`
> `sudo dnf install -y virt-manager weston xrdp openbox chromium firefox thunar xfce4-terminal xfce4-taskmanager mousepad dbus-daemon gvfs gvfs-smb gvfs-sftp
`

Add an unprivileged user `admin` to `sudo` and `libvirt` groups:

```sh
/usr/sbin/usermod -aG sudo admin && /usr/sbin/usermod -aG libvirt admin
```

> [!NOTE]
> RHEL-descendants: `/usr/sbin/usermod -aG libvirt admin`

Exit `su -` and SSH session, re-login.

### Configuration

Enable and start `libvirtd` and `xrdp`:

```sh
sudo systemctl enable --now libvirtd
sudo systemctl enable --now xrdp
```

(Optional, Debian only) if you prefer `cockpit`:

```sh
sudo systemctl enable --now cockpit
```

> [!NOTE]
> RHEL-descendants will require:
> `cat << 'EOF' | tee "${HOME}/.xinitrc"
export XDG_CURRENT_DESKTOP=openbox
exec dbus-run-session -- openbox-session
EOF
cd ${HOME} && chmod +x .xinitrc && ln -s .xinitrc .xsession && ln -s .xinitrc .Xclients && ln -s .xinitrc startwm.sh`

At this point you should be able to RDP the Openbox in guest vm via `mstsc.exe`, `xfreerdp`/`wlfreerdp`, `Remmina` (Note: modern distros include `xfreerdp3`/`wlfreerdp3`, so craft symlinks in `/usr/bin` by hand):

```sh
mkdir ${HOME}/shared
xfreerdp /w:1600 /h:900 +clipboard /d:local /u:admin /p:admin /v:unix /port:3389 /drive:shared,${HOME}/shared
```

Right click to see Openbox menu

### Weston

Deploy [weston-runner](./weston-runner) to guest, launch via SSH

Use RDP client to connect to Weston at 3390 port:

```sh
xfreerdp /w:1600 /h:900 +clipboard /d:local /u:admin /p:admin /v:unix /port:3390
```

Weston got no menu, so use terminal `setsid --fork virt-manager &` or [gui](./gui) wrapper to launch `virt-manager` and detach it from terminal window

### VNC

```sh
vncviewer 0.0.0.0$(virsh vncdisplay unix)
```

### libvirtd & virsh configuration

> [!NOTE]
> 'Nested' virtualization fails with `Debian` (host & guest network address spaces `192.168.122.0/24` clash):
> use `sudo virsh net-edit default` to switch `nested` network to `192.168.123.0/24` or alike

Configure networks startup (must) `sudo virsh net-autostart default && sudo virsh net-start default`

Configure userspace libvirt (should, convenience):

```sh
mkdir -p ${HOME}/.config/libvirt/
cat << 'EOF' | tee -a ${HOME}/.config/libvirt/libvirt.conf
uri_default = "qemu:///system"
EOF
```

### Guest name resolution

Host: install the Libvirt NSS plugin (`sudo apt install libnss-libvirt`, `sudo dnf install libvirt-nss`, ...).

Edit `/etc/nsswitch.conf`, line starting with `hosts:`, append `libvirt libvirt_guest` to the left of `dns`

### SSH connectivity

Host: generate SSH key for rsync & access: `mkdir -p ${HOME}/.ssh/unix/ && ssh-keygen -t rsa -b 4096 -C "dummy@dummy.org" -f ${HOME}/.ssh/unix/id_rsa`. Deploy the pair to guest's `${HOME}/.ssh/`.

Host:

```sh
cat << 'EOF' | tee -a ${HOME}/.ssh/config
Host unix
    HostName unix
    User admin
    IdentityFile ~/.ssh/unix/id_rsa
    IdentitiesOnly yes
EOF
```

Host:

```sh
ssh-copy-id -i ~/.ssh/unix/id_rsa admin@unix
```

Guest: `ssh-copy-id 127.0.0.2`, verify paswordless login `ssh 127.0.0.2`

### Configuration for tests (optional)

A [Semi-automated integration test](./test-runner.sh) involves three VMs: `a` (running), `b` (shut off), `c` (suspended). [alpine image](https://alpinelinux.org/cloud/) drives those.

Guest: create a prototype disk

```sh
curl -LO https://dl-cdn.alpinelinux.org/alpine/v3.24/releases/cloud/generic_alpine-3.24.1-x86_64-bios-tiny-r0.qcow2
qemu-img convert -O qcow2 -c -o compression_type=zstd generic_alpine*.qcow2 prototype.qcow2
```

Create future VMs disks out of a prototype:

```sh
for item in a b c; do sudo cp prototype.qcow2 /var/lib/libvirt/images/"$item".qcow2; done
```

Create VMs:

```sh
for item in a b c; do virt-install --name "$item"  --ram 768 --vcpus 2 --disk path=/var/lib/libvirt/images/"$item".qcow2,format=qcow2,bus=virtio --os-variant generic --network network=default --graphics none --import --noautoconsole --noreboot ; done
```

Create a blank prototype disk:

```sh
qemu-img create -f qcow2 blank-prototype.qcow2 256M
```

Create blank prototype disks for VMs a & b:

```sh
for item in a b; do sudo cp blank-prototype.qcow2 /var/lib/libvirt/images/"$item$item".qcow2; done
```

Attach the blank disk to VMs a & b:

```sh
for item in a b; do virsh attach-disk "$item" /var/lib/libvirt/images/"$item$item".qcow2 vdb --driver qemu --subdriver qcow2 --config; done
```

Tidy up:

```sh
cd ${HOME} && rm *.qcow2
```

With `virt-manager` VM configuration.

Check if `virsh list --all` lists machines a & b

With test VM create `/backup-vm/` & `/other_backup/`, assign access rights to unprivileged user (`${USER}`):

```sh
sudo mkdir -p /backup-vm/ /other_backup/ && sudo setfacl -d -R -m u:${USER}:rwx /backup-vm/ /other_backup/ && sudo chown -R `id -u`:`id -g` /backup-vm/ /other_backup/
```

Host: launch a [Semi-automated integration test](./test-runner.sh), verify it pass

As source tree is now deployed onto the VM, configure Openbox (open terminal on Win+Enter/Return, quit Openbox on Ctrl+Alt+BackSpace):

Deploy `openbox-rc.xml` to home dir.

```sh
mkdir -p ~/.config/openbox
cp ~/libvirt-backup/openbox-rc.xml ~/.config/openbox/rc.xml
```

### Locale (optional)

Scripts parse `virsh` output, which is locale-dependant

Install, e.g. a `ru_RU.UTF-8` locale

```sh
sudo apt install locales
sudo dpkg-reconfigure locales
locale -a
```

## Wrap up

Cockpit, if enabled via `systemd`, requires no configuration, available at [link](https://unix:9090) from both host and guest

Turn off the VM, navigate to the directory with disk we created `debian.qcow2`, compact the image:

```sh
qemu-img convert -O qcow2 -c -o compression_type=zstd debian.qcow2 debian-prototype.qcow2
```
