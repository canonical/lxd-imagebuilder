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
