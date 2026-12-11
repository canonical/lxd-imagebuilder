# Measuring split image deltas

Run `test/measure-vcdiff OLD NEW PATCH` on the two published payloads.
For a VM use `disk.qcow2`. For a container use `rootfs.squashfs`.
The tool defaults to the original publisher settings (`xdelta3 -e -9 -s`),
times encoding and decoding separately, then hashes the decoded file and
the full target. Put the patch on a filesystem with enough space for both
the patch and a decoded target.

## Compare encoders on the same published VM

For VM sources larger than 64 MiB, the publisher searches a 256 MiB source
window at level 3. Run both encoders against the same pair. Each patch can
be applied to the existing full download with ordinary `xdelta3 -d -s`.

```sh
timeout 900s test/measure-vcdiff A/disk.qcow2 B/disk.qcow2 original.vcdiff
timeout 900s test/measure-vcdiff --level 3 --source-window 268435456 \
    A/disk.qcow2 B/disk.qcow2 wider.vcdiff
```

On the published December 10–11, 2026 amd64 pairs, both cases used identical
source and target SHA-256 values. Sizes are decimal MB.

| Series | Full MB | Original patch MB | Wider-window patch MB |
| --- | ---: | ---: | ---: |
| Ubuntu Noble desktop | 1,196.67 | 718.23 | 574.34 |
| openSUSE 16.0 | 251.53 | 194.84 | 148.55 |
| Debian bookworm | 374.76 | 172.40 | 171.38 |
| Alpine 3.22 | 135.45 | 18.55 | 18.07 |
| Alpine edge | 152.44 | 44.57 | 44.48 |

On Noble, level 9 with the same wider window produced a 573.68 MB patch
at 835 MiB peak encoder RSS. Level 3 used 451 MiB. The original encoder
used 259 MiB. The client used about 100 MiB to decode the new patch.

## Earlier QCOW2 geometry experiment

Use two consecutive images from the same architecture, variant and release.
Keep the original basenames in separate directories. Verify both downloads
against their Simple Streams SHA-256 values. For the Debian 12 amd64 default
VM pair of December 10–11, 2026, the serials were `20261210_0343` and
`20261211_0343`. Their payload SHA-256 values were
`67f1a353268de59776537222059755a6fb4cf614103a2718aa6856774cafa818`
and `ae8f80a7cfeba5b71bc497d0a7b7d8704629e92571d242105eafca2cc98464d1`.

With the old and new published files under `A/` and `B/`, run the following
from the repository root on a machine with QEMU, xdelta3 and Python 3.
These conversions hold every guest-visible sector fixed. For a builder
comparison, capture its unmounted raw disks and convert them with `-f raw`.

```sh
mkdir -p candidate/A candidate/B
for day in A B; do
    timeout 900s qemu-img convert -f qcow2 -O qcow2 -c -o cluster_size=4096 \
        "$day/disk.qcow2" "candidate/$day/disk.qcow2"
    timeout 900s qemu-img compare -f qcow2 -F qcow2 \
        "$day/disk.qcow2" "candidate/$day/disk.qcow2"
done
timeout 900s test/measure-vcdiff A/disk.qcow2 B/disk.qcow2 current.vcdiff
timeout 900s test/measure-vcdiff A/disk.qcow2 candidate/B/disk.qcow2 first.vcdiff
timeout 900s test/measure-vcdiff candidate/A/disk.qcow2 candidate/B/disk.qcow2 daily.vcdiff
```

Multiply the full-request count by the new full size, and the delta-request
count by the patch size. Add the two to estimate download traffic. Model
the first update separately because its source uses the old cluster size.
With the original encoder the public Debian pair gave 172.40 MB for the current patch, 349.73 MB
for the first update, and 21.54 MB for the next candidate-format update of
the same content. The new full payload grew from 374.76 MB to 402.09 MB.

## Controlled Debian builds

Four frozen trees came from the unbooted VM and container payloads for the
two serials above. The package manifests differed only in `openssh-client`,
version `1:9.2p1-2+deb12u9` on A and `1:9.2p1-2+deb12u10` on B. Each
`pack-lxd` run started with a fresh overlay, ran the production post-files
hooks, and generated new filesystem and partition identifiers. The baseline
was `ab42f348`. Both formats used QEMU 10.2.1, zlib and xdelta3 3.0.11.
Times below are wall seconds. Sizes are decimal MB.

| Build pair | Full MB | Patch MB | MB/request | Encode s | Decode s |
| --- | ---: | ---: | ---: | ---: | ---: |
| VM, 64 KiB | 374.47 | 184.50 | 285.19 | 60.79 | 1.17 |
| VM, same raw disks, 4 KiB | 401.57 | 32.82 | 228.26 | 11.97 | 0.49 |
| VM, independently formatted pair, 64 KiB | 374.41 | 151.86 | 269.81 | 49.30 | 0.87 |
| VM, same independent pair, 4 KiB | 401.57 | 50.18 | 236.42 | 17.56 | 0.55 |
| Container, baseline | 109.80 | 2.562 | 78.70 | 1.49 | 0.11 |
| Container, updated builder | 109.80 | 2.562 | 78.70 | 1.34 | 0.08 |

The request weights were 47% delta for VMs and 29% for containers. Whole
VM packs of B from the frozen tree took 31.61 s and 50.94 s for the two
formats. Container packs took 26.95 s and 24.96 s. On the first VM pair,
moving from 64 KiB to 4 KiB cost 91.63 MB/request on the transition and
saved 56.93 MB/request on subsequent comparable updates.

Two independent packs of an identical A tree gave a 38.04 MB raw-disk delta,
a 159.52 MB baseline QCOW2 delta and a 0.151 MB SquashFS delta. Ext4 moved
file extents while preserving their contents. In the raw disk, 95% of
nonzero 4 KiB blocks matched somewhere in the preceding build. Only 53%
of 64 KiB regions matched. Smaller compressed clusters allow xdelta3 to
reuse these moved blocks in the published file.

APT already cleaned downloaded packages. A final trim reclaimed 8–36 KiB
on the two tested VM disks. Truncating five text logs saved 0.013 MB per
container request and increased measured VM traffic. The 4 KiB conversion
also increased fresh Debian VM downloads by about 7%. A reconstructed Debian
container and VM both reached the systemd multi-user target with the expected package,
setuid permissions and file capabilities.
