# AMD GPU (VAAPI / ROCm) on Proxmox VE for LXC

## Context & scope

This document summarizes **the configuration of the AMD Radeon RX 6700 XT GPU** on the Proxmox VE server and its exposure to several LXC containers:

- **Ollama LXC** (CT `21211434`): AI / LLM with ROCm + Vulkan
- **Plex LXC** (CT `20232400`): hardware video transcoding through VAAPI
- **Jellyfin LXC** (CT `20308096`): hardware video transcoding through VAAPI
- **ComfyUI LXC** (CT `21608188`): working VAAPI (ROCm/PyTorch for Stable Diff not covered here)

> ⚠️ **Important**
>
> - This README covers **the exposure of the GPU** and the **VAAPI/ROCm tests** inside the containers.
> - The detailed application configuration (Plex/Jellyfin/ComfyUI UI, Ollama models, ComfyUI workflows, etc.) is not described here.
> - For ComfyUI, only the **VAAPI** part is validated. The **ROCm + PyTorch** stack for Stable Diff will be documented separately.

---

## 1. Prerequisites on the Proxmox VE side

### 1.1 Proxmox host

- Proxmox VE 8.x with kernel:

```bash
uname -a
Linux pve 6.8.12-16-pve ...
```

- AMD GPU visible:

```bash
lspci -nnk | grep -A2 'VGA compatible controller'
# ... AMD Radeon RX 6700 XT ...
# Kernel driver in use: amdgpu
```

- GPU devices on the host:

```bash
ls -l /dev/kfd /dev/dri
crw-rw---- 1 root render 234, 0 ... /dev/kfd
total 0
drwxr-xr-x 2 root root         80 ... by-path
crw-rw---- 1 root video  226,   0 ... card0
crw-rw---- 1 root render 226, 128 ... renderD128
```

### 1.2 Important groups on the host

```bash
grep -w 'video\|render' /etc/group
video:x:44:
render:x:993:
```

These GIDs are reused in the LXC configs to correctly map the rights on the devices.

---

## 2. General LXC rules

For all the containers using the GPU:

1. **Do not use `pct restart`**. Always do:

   ```bash
   pct stop <CTID>
   pct start <CTID>
   ```
2. LXC in **unprivileged** mode (`unprivileged: 1`) when supported by the template (this is the case here for Ollama & ComfyUI).
3. Exposure of the GPU through `devX:` in the LXC conf, reusing the GIDs of the host:

   - `/dev/dri/renderD128` → GID **44** (group `video`)
   - `/dev/kfd` → GID **993** (group `render` on the host / `kvm` or equivalent in the LXC)

---

## 3. Ollama LXC: ROCm + Vulkan (CT 21211434)

### 3.1 LXC configuration (`/etc/pve/lxc/21211434.conf`)

```ini
# ROCm / AMD GPU for Ollama
arch: amd64
cmode: shell
cores: 8
memory: 32768
swap: 0
hostname: ollama-lxc
ostype: ubuntu
unprivileged: 1
nameserver: 192.168.20.1
searchdomain: z-server.me
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:3D:C3:0A,ip=192.168.20.212/24,ip6=auto,type=veth
rootfs: vm-docker:vm-21211434-disk-0,size=200G
startup: order=15
tags: community-script;linux;lxc;marechal;remote;server;ssh;webserver

# GPU
dev0: /dev/kfd,gid=993,uid=0
dev1: /dev/dri/renderD128,gid=44
```

> 💡 Here, we **do not use** a `lxc.mount.entry` for `/dev/dri`, only the `dev0/dev1` lines.

### 3.2 ROCm installation (in the LXC)

Ollama LXC is based on **Ubuntu 24.04**, with ROCm 6.2.4:

```bash
# In the CT 21211434
rocminfo | grep -i gfx | head
# Name: gfx1030
# amdgcn-amd-amdhsa--gfx1030
```

Global variables for the GPU:

```bash
cat <<'EOF' >> /etc/environment
HSA_OVERRIDE_GFX_VERSION=10.3.0
ROCR_VISIBLE_DEVICES=0
EOF
```

Then installation of Ollama through the official script:

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 3.3 Enabling Vulkan and ROCm for Ollama

systemd override:

```bash
mkdir -p /etc/systemd/system/ollama.service.d

cat <<'EOF' >/etc/systemd/system/ollama.service.d/override.conf
[Service]
Environment="OLLAMA_VULKAN=1"
Environment="HSA_OVERRIDE_GFX_VERSION=10.3.0"
Environment="ROCR_VISIBLE_DEVICES=0"
EOF

systemctl daemon-reload
systemctl restart ollama
```

### 3.4 Checks

- GPU detected by ROCm:

```bash
rocminfo | grep -i gfx | head
# gfx1030 ...
```

- Ollama log, ROCm detection:

```bash
journalctl -u ollama -n 40 --no-pager | grep -E 'inference compute|ROCm0'
# inference compute id=0 library=ROCm compute=gfx1030 name=ROCm0 description="AMD Radeon RX 6700 XT" ...
```

Ollama then uses the GPU through ROCm/Vulkan.

---

## 4. Plex LXC: VAAPI (CT 20232400)

### 4.1 LXC configuration (`/etc/pve/lxc/20232400.conf`)

```ini
# Plex LXC: AMD GPU for VAAPI
arch: amd64
cmode: shell
cores: 12
memory: 4096
swap: 2048
hostname: plex
ostype: ubuntu
unprivileged: 1
nameserver: 192.168.20.1
searchdomain: z-server.me
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:2C:BF:A3,ip=192.168.20.202/24,type=veth
rootfs: vm-docker:vm-20232400-disk-0,size=300G
startup: order=4
tags: community-script;linux;lxc;marechal;media;server;share;ssh;webserver

# GPU VAAPI
dev0: /dev/dri/renderD128,gid=44
lxc.cgroup2.devices.allow: c 226:* rwm
lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir
```

### 4.2 Groups in the container

```bash
grep -w 'video\|render' /etc/group
# video:x:44:plex
# render:x:118:plex
```

> Check that the user **`plex`** is indeed in `video` **and** `render`.

### 4.3 VAAPI packages + FFmpeg test

```bash
apt update
apt install -y vainfo mesa-va-drivers ffmpeg
export LIBVA_DRIVER_NAME=radeonsi

vainfo | egrep 'Driver version|VAProfile'
# Driver version: Mesa Gallium ... for AMD Radeon RX 6700 XT ...
# VAProfileH264* / HEVC* / VP9* / AV1* ...
```

Hardware encoding test:

```bash
ffmpeg -v verbose \
  -init_hw_device vaapi=va:/dev/dri/renderD128 \
  -filter_hw_device va \
  -f lavfi -i testsrc2=size=1920x1080:rate=30 \
  -t 5 \
  -vf 'format=nv12,hwupload' \
  -c:v h264_vaapi \
  -f null -
```

If the test passes, VAAPI is functional for Plex (to be enabled afterwards in the Plex UI).

---

## 5. Jellyfin LXC: VAAPI (CT 20308096)

### 5.1 LXC configuration (`/etc/pve/lxc/20308096.conf`)

```ini
# Jellyfin LXC: AMD GPU for VAAPI
arch: amd64
cmode: shell
cores: 12
memory: 6144
swap: 2048
hostname: jellyfin
ostype: ubuntu
unprivileged: 1
nameserver: 192.168.20.1
searchdomain: z-server.me
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:E7:9C:CC,ip=192.168.20.203/24,type=veth
rootfs: vm-docker:vm-20308096-disk-0,size=100G
startup: order=5
tags: community-script;linux;lxc;marechal;media;server;share;ssh;webserver

# GPU VAAPI
lxc.cgroup2.devices.allow: c 226:* rwm
lxc.mount.entry: /dev/dri dev/dri none bind,optional,create=dir
```

(Here we use only `/dev/dri` for VAAPI, not `/dev/kfd`.)

### 5.2 Groups in the container

```bash
grep -w 'video\|render' /etc/group
# video:x:44:jellyfin
# render:x:104:jellyfin
```

### 5.3 VAAPI packages + FFmpeg test

Same principle as Plex:

```bash
apt update
apt install -y vainfo mesa-va-drivers ffmpeg
export LIBVA_DRIVER_NAME=radeonsi

vainfo | egrep 'Driver version|VAProfile'
ffmpeg -v verbose \
  -init_hw_device vaapi=va:/dev/dri/renderD128 \
  -filter_hw_device va \
  -f lavfi -i testsrc2=size=1920x1080:rate=30 \
  -t 5 \
  -vf 'format=nv12,hwupload' \
  -c:v h264_vaapi \
  -f null -
```

Once validated, VAAPI is enabled in the Jellyfin UI (**Playback / Transcoding** section).

---

## 6. ComfyUI LXC: VAAPI (CT 21608188)

### 6.1 LXC configuration (`/etc/pve/lxc/21608188.conf`)

```ini
# ComfyUI LXC: AMD GPU (VAAPI)
arch: amd64
cmode: shell
cores: 4
memory: 32768
swap: 512
hostname: comfyui
ostype: debian
unprivileged: 1
nameserver: 192.168.20.1
searchdomain: z-server.me
net0: name=eth0,bridge=vmbr20,gw=192.168.20.1,hwaddr=BC:24:11:40:40:37,ip=192.168.20.216/24,type=veth
rootfs: vm-docker:vm-21608188-disk-0,size=100G
startup: order=15
tags: ai;community-script

# GPU
dev0: /dev/kfd,gid=993,uid=0
dev1: /dev/dri/renderD128,gid=44
```

> Here we replicate the same principle as for Ollama (ROCm possible later), but we mainly validate **VAAPI**.

### 6.2 Groups & devices in the LXC

```bash
ls -l /dev/kfd /dev/dri/renderD128
# /dev/dri/renderD128 → root video
# /dev/kfd          → root kvm (ou groupe équivalent)

grep -w 'video\|render' /etc/group
# video:x:44:root
# render:x:992:root
```

### 6.3 VAAPI packages + FFmpeg test

```bash
apt update
apt install -y vainfo mesa-va-drivers mesa-vulkan-drivers ffmpeg
export LIBVA_DRIVER_NAME=radeonsi

vainfo --display drm --device /dev/dri/renderD128 \
  | egrep 'Driver version|VAProfile'
# Driver version: Mesa Gallium driver 25.0.7-2 for AMD Radeon RX 6700 XT ...
```

Encode test:

```bash
ffmpeg -v verbose \
  -init_hw_device vaapi=va:/dev/dri/renderD128 \
  -filter_hw_device va \
  -f lavfi -i testsrc2=size=1920x1080:rate=30 \
  -t 5 \
  -vf 'format=nv12,hwupload' \
  -c:v h264_vaapi \
  -f null -
```

If this test passes, the VAAPI acceleration works and ComfyUI can take advantage of it for some video operations (depending on the nodes used).

---

## 7. Quick summary

| CT | Service | OS | Exposed GPU | Main usage | Validation test |
| -------: | -------- | ------ | ----------------------------- | ---------------------- | -------------------------------------- |
| 21211434 | Ollama | Ubuntu | `/dev/kfd` + `renderD128` | LLM through ROCm/Vulkan | `rocminfo`, `journalctl -u ollama` |
| 20232400 | Plex | Ubuntu | `/dev/dri` (VAAPI) | Video transcoding | `vainfo` + `ffmpeg h264_vaapi` |
| 20308096 | Jellyfin | Ubuntu | `/dev/dri` (VAAPI) | Video transcoding | `vainfo` + `ffmpeg h264_vaapi` |
| 21608188 | ComfyUI | Debian | `/dev/kfd` + `renderD128` | AI / video (VAAPI ok) | `vainfo` + `ffmpeg h264_vaapi` |

This README serves as the **single reference** for the exposure of the AMD RX 6700 XT GPU to the LXC containers on Proxmox VE.
Any new GPU LXC (another service) can be based on these configuration models.
