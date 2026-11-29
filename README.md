<p align="center">For Iran, with love 💚🤍🧡</p>

# OpenStack Linux Image Factory

A robust Bash script to build, customize, and upload cloud images to OpenStack Glance.

This tool automates the entire lifecycle of preparing a cloud-ready image:
downloading (or using a local file), verifying checksum, converting to RAW,
installing guest packages, cleaning up with `virt-sysprep`, and uploading to
Glance with proper metadata. It also offers an interactive mode, flexible
cleanup prompts, and **first-class support for Multistore Glance deployments**
(RBD, Cinder, etc.).

---

## Features

- **Download from URL** or **use a local image file**
- **SHA256 checksum verification** (optional, URL mode only)
- **Automatic format detection** (qcow2, raw, etc.) and conversion to RAW
- **Guest customization**:
  - Installs `qemu-guest-agent`, `cloud-init`, `openssh-server`
  - Cleans cloud-init state
  - Runs targeted `virt-sysprep` operations (machine-id, ssh host keys, dhcp leases, bash history, tmp files)
- **Upload to OpenStack Glance** with:
  - Custom properties (`os_distro`, `os_version`, `architecture`, `hw_disk_bus`, `hw_qemu_guest_agent`)
  - Visibility control (`public`, `private`, `shared`, `community`)
  - Option to skip upload (`--no-upload`)
- **Multistore Glance support** (NEW):
  - Avoids HTTP 500 errors on `POST /v2/images/{id}/file` in Multistore environments
  - Two-step upload: create image record → `glance image-upload --store <STORE>`
  - Store validation against `openstack image store list` before build starts
  - Retry-friendly error messages (image ID preserved on failure)
- **Interactive mode** (`-i`) – prompts for all parameters, including Multistore
- **Work directory preservation** (`--keep-workdir`)
- **Smart cleanup** – asks before deleting source and RAW files (in a TTY)
- **Detailed logging** – all output saved to `build.log`
- **Error handling** – clear error messages and automatic trap

---

## Prerequisites

Ensure the following tools are installed and available in your `PATH`:

| Tool | Package (Debian/Ubuntu) | Purpose |
|------|--------------------------|---------|
| `curl`, `wget` | `curl`, `wget` | Downloading images and checksums |
| `qemu-img` | `qemu-utils` | Image format detection and conversion |
| `virt-customize`, `virt-sysprep`, `virt-ls`, `virt-cat` | `libguestfs-tools` | Guest image customization and inspection |
| `sha256sum` | `coreutils` | Checksum calculation |
| `python3` | `python3` | JSON parsing (for format detection) |
| `openstack` | `python3-openstackclient` | Uploading image to Glance, listing stores |
| `glance` | `python3-glanceclient` | **Required only for Multistore mode** (`--store`) |

You also need a working OpenStack environment with valid credentials
(e.g., `clouds.yaml` or environment variables like `OS_AUTH_URL`,
`OS_USERNAME`, etc.).

> **Note:** `virt-customize` and `virt-sysprep` may require root privileges
> or membership in the `libvirt` group. Run the script with appropriate
> permissions.

---

## Installation

Download the script and make it executable:

```bash
curl -O https://your-repo/linux_Image_Factory.sh
chmod +x linux_Image_Factory.sh
```

Place it anywhere in your PATH or run it directly.

---

## Usage

### Non-interactive (classic)

```bash
./linux_Image_Factory.sh [OPTIONS] <IMAGE_NAME> <VERSION> [DOWNLOAD_URL]
```

- `IMAGE_NAME` – Name of the image in Glance (spaces allowed; they will be replaced with `_` in file paths)
- `VERSION` – Version string (e.g., `22.04`, `12`)
- `DOWNLOAD_URL` – URL to download the source image (optional if `--local-file` is used)

### Interactive

```bash
./linux_Image_Factory.sh -i
```

The script will guide you through all parameters step by step, including:

- Image name and version
- Source type (URL or local file)
- Checksum URL (optional)
- OS distro property (optional)
- Upload to Glance? (y/N)
- Visibility (if uploading)
- Multistore? (y/N) – if yes, lists available stores and prompts for selection
- Keep work directory for debugging
- Final confirmation summary

### Options

| Option | Description |
|--------|-------------|
| `-i, --interactive` | Run in interactive mode (prompts for all parameters) |
| `--local-file PATH` | Use a local image file instead of downloading. `DOWNLOAD_URL` becomes optional. |
| `--checksum-url URL` | URL to a checksum file (e.g., `SHA256SUMS`). Only valid when downloading from URL. |
| `--os-distro DISTRO` | Value for the `os_distro` property in Glance. If omitted, the property is not set. |
| `--store STORE` **(NEW)** | Upload to a specific Glance store (Multistore mode). Store is validated against `openstack image store list`. |
| `--no-upload` | Build the image but do not upload to Glance. |
| `--visibility {public\|private\|shared\|community}` | Visibility of the uploaded image. Default: `public`. |
| `--keep-workdir` | Keep the entire work directory (including source and logs) after completion. |
| `-h, --help` | Show help message and exit. |

> **Mutual exclusion:** `--store` has no effect when combined with `--no-upload`;
> a warning is printed and the store value is ignored.

---

## Multistore Glance Support

In environments where Glance is backed by multiple stores (e.g., `rbd`,
`cinder_store`, `swift`), a single-step upload using
`openstack image create --file <RAW>` can fail with:

```text
HttpException: 500: Server Error for url:
  https://.../v2/images/<uuid>/file, Internal Server Error
```

This happens because the Glance API does not know which store to target
during the streaming upload. The correct two-step flow is:

```bash
# 1. Create the image record (metadata only)
IMAGE_ID=$(openstack image create "Ubuntu-22.04" \
  --disk-format raw --container-format bare --public \
  -f value -c id)

# 2. Upload the binary to the chosen store
glance image-upload --store rbd "$IMAGE_ID" --file ubuntu2204.raw
```

### How the script handles this

When `--store <STORE>` is provided (or the interactive prompt is answered with
`y` and a store is selected), the script:

1. Validates the store against `openstack image store list` before starting
   the long build process. If the store does not exist, the script exits
   immediately with the list of available stores.
2. Creates the image record via `openstack image create` (no `--file`),
   capturing the returned UUID.
3. Uploads the RAW file via `glance image-upload --store <STORE>`.
4. On upload failure, the image UUID is preserved and a retry command is
   printed, allowing you to resume without rebuilding.
5. Verifies the final image via `openstack image show <ID>`.

### Listing available stores

You can inspect available stores manually at any time:

```bash
openstack image store list
```

Example output:

```text
+--------------+-----------------------------------+---------+
| ID           | Description                       | Default |
+--------------+-----------------------------------+---------+
| rbd          | None                              | None    |
| cinder_store | Cinder Store backed by PowerStore | True    |
+--------------+-----------------------------------+---------+
```

Pass the `ID` column value to `--store`:

```bash
./linux_Image_Factory.sh --store rbd ...
```

---

## Examples

### 1. Download Ubuntu 22.04, verify checksum, upload as public (single store)

```bash
./linux_Image_Factory.sh \
  --checksum-url https://cloud-images.ubuntu.com/releases/22.04/release/SHA256SUMS \
  --os-distro ubuntu \
  --visibility public \
  "Ubuntu 22.04" "22.04" \
  "https://cloud-images.ubuntu.com/releases/22.04/release/ubuntu-22.04-server-cloudimg-amd64.img"
```

### 2. Use a local Debian image, upload as private

```bash
./linux_Image_Factory.sh \
  --local-file /data/images/debian-12-generic-amd64.qcow2 \
  --os-distro debian \
  --visibility private \
  "Debian 12" "12"
```

### 3. (NEW) Multistore – upload to the `rbd` store

```bash
./linux_Image_Factory.sh \
  --store rbd \
  --checksum-url https://cloud-images.ubuntu.com/releases/22.04/release/SHA256SUMS \
  --os-distro ubuntu \
  --visibility private \
  "Ubuntu 22.04" "22.04" \
  "https://cloud-images.ubuntu.com/releases/22.04/release/ubuntu-22.04-server-cloudimg-amd64.img"
```

### 4. (NEW) Multistore – upload to Cinder store

```bash
./linux_Image_Factory.sh \
  --store cinder_store \
  --local-file /data/images/rocky-9.qcow2 \
  --os-distro rocky \
  --visibility public \
  "Rocky Linux 9" "9"
```

### 5. (NEW) Multistore – interactive mode with store selection

```bash
./linux_Image_Factory.sh -i
# Answer "Do you use Multistore Glance? (y/N):" with "y"
# Then pick a store from the numbered list.
```

### 6. Interactive mode (single store)

```bash
./linux_Image_Factory.sh -i
```

### 7. Build only, no upload

```bash
./linux_Image_Factory.sh \
  --no-upload \
  --os-distro centos \
  "CentOS Stream 9" "9" \
  "https://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2"
```

---

## Workflow Overview

1. **Argument parsing** – validates inputs and sets defaults.
2. **Store validation** – (if `--store` is set) checks `openstack image store list`.
3. **Directory preparation** – creates a timestamped work directory under `./image-build/`.
4. **Source acquisition** – downloads from URL or copies from local file.
5. **Checksum verification** – if `--checksum-url` provided (URL mode only).
6. **Format detection** – uses `qemu-img info` to determine source format.
7. **Conversion to RAW** – `qemu-img convert` to raw format.
8. **Guest customization**:
   - Installs required packages via `virt-customize`.
   - Cleans cloud-init state.
   - Runs `virt-sysprep` with selected operations.
9. **SHA256 calculation** – saves checksum alongside the RAW file.
10. **Upload to Glance** – unless `--no-upload` is given.
    - Single-store mode: one-shot `openstack image create --file`.
    - Multistore mode: `openstack image create` (metadata) → `glance image-upload --store`.
11. **Final report** – shows paths, checksum, image ID (if Multistore), and upload status.
12. **Cleanup prompts** – if run interactively, asks whether to delete the source and RAW files.

---

## Directory Structure

After a successful run, the work directory looks like this:

```text
image-build/
└── <IMAGE_NAME_SAFE>-<VERSION>-<TIMESTAMP>/
    ├── source/               # Downloaded or copied source image
    ├── build/
    │   ├── <IMAGE_NAME_SAFE>-<VERSION>.raw
    │   └── <IMAGE_NAME_SAFE>-<VERSION>.raw.sha256
    └── logs/
        └── build.log
```

`IMAGE_NAME_SAFE` is the image name with spaces replaced by underscores.

---

## Cleanup Behavior

- By default, the script does **not** delete the source image or the RAW file.
- After a successful build, if standard input/output is a TTY, it prompts:
  - `Delete source file? (default: No)`
  - `Delete RAW file? (default: No)`
- If you answer `y`, the corresponding file (and SHA256 for RAW) is removed.
- Empty directories are cleaned up afterwards (unless `--keep-workdir` is used).
- In non-interactive environments (e.g., CI/CD), no prompts appear and all
  files are preserved.
- The RAW file and its SHA256 are never deleted automatically.

---

## Notes & Tips

- Spaces in image names are replaced with `_` for directory and file names,
  but the original name (with spaces) is used in Glance.
- Visibility default is `public`. Change it with `--visibility private` etc.
- Checksum verification is only performed when downloading from a URL.
  It is skipped for local files.
- `os_distro` property is optional; if not provided, it is omitted from the
  Glance image properties.
- Multistore mode requires the `python3-glanceclient` package (for the
  `glance` CLI). The script checks for it only when `--store` is used.
- Retry after a failed Multistore upload: the image record stays in Glance
  with `status=queued`. Re-upload without rebuilding using:

  ```bash
  glance image-upload --store <STORE> <IMAGE_ID> --file <RAW_PATH>
  ```

- The script requires a working OpenStack CLI configuration. Test with
  `openstack image list` and `openstack image store list` before running.
- If you encounter permission errors with `virt-customize`, try running the
  script with `sudo` or add your user to the `libvirt` group.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Command 'virt-customize' not found` | Install `libguestfs-tools`. |
| `openstack: command not found` | Install `python3-openstackclient`. |
| `glance: command not found` | Install `python3-glanceclient` (required only for `--store`). |
| `Unable to authenticate` | Source your OpenStack RC file or configure `clouds.yaml`. |
| `qemu-img: Could not open ... Permission denied` | Run with `sudo` or ensure proper file permissions. |
| `virt-customize: error: libguestfs error` | Check that `/dev/kvm` is accessible and user is in `kvm`/`libvirt` group. |
| `HttpException: 500 ... /v2/images/<id>/file` | Use `--store <STORE>` to enable Multistore two-step upload. |
| `Store '<name>' not found` | Run `openstack image store list` and use an exact ID from the output. |
| `Failed to upload image to store '<name>'` | The image record is preserved; retry with the `glance image-upload` command printed in the error message. |
| Image stuck in `queued` status | Multistore upload failed mid-flight; either retry the upload or `openstack image delete <ID>`. |

---

## Changelog

### v2 – Multistore Support

- Added `--store STORE` option for Multistore Glance uploads.
- Added interactive Multistore prompt with live store listing.
- Added store validation against `openstack image store list` before build.
- Added two-step upload flow (`openstack image create` + `glance image-upload`).
- Added retry-friendly error messages preserving the image UUID.
- Added conditional `glance` CLI check (only required for Multistore).
- Added a `python3` presence check to prerequisites.
- Fixed whitespace trimming in `openstack ... -f value` output.
- Fixed conflict handling between `--store` and `--no-upload`.

### v1 – Initial Release

- Download or local-file source, checksum verification, RAW conversion.
- Guest customization (`qemu-guest-agent`, `cloud-init`, `openssh-server`).
- `virt-sysprep` cleanup, SHA256 output.
- Single-store Glance upload with metadata and visibility.
- Interactive mode, work-dir preservation, smart cleanup prompts, logging.

---

## License

This script is provided as-is, without warranty of any kind.
You are free to use, modify, and distribute it as needed.

## Author

Created for streamlining OpenStack cloud image preparation.
Feel free to contribute improvements or report issues.
