# Kernel Patches for OpenFrame

These patches should be sufficient to get you compiling a new Linux kernel which works with your lovely **OpenFrame** device from OpenPeak. In addition, this repository now builds the `.deb` packages used for system images, available on the [Releases](https://github.com/birdslikewires/openframe-kernel/releases) page.

## Installing via apt

Kernels are built automatically using Debian Trixie (i386) and published to an apt repository at [kernel.openbeak.net](https://kernel.openbeak.net). New upstream 6.18.x releases should be picked up within a few hours.

To add the repository:

```bash
sudo curl -fsSL https://kernel.openbeak.net/key.gpg -o /etc/apt/keyrings/openframe-kernel.gpg
echo "deb [signed-by=/etc/apt/keyrings/openframe-kernel.gpg] https://kernel.openbeak.net/ trixie 6.18" | sudo tee /etc/apt/sources.list.d/openframe-kernel.list
sudo apt update
sudo apt install linux-image-openframe-6.18
```

This installs a metapackage that tracks the latest 6.18.x kernel. Future point releases will then appear via `apt upgrade`:

```bash
sudo apt update
sudo apt upgrade
sudo apt autoremove
```

Adding the repository to earlier Trixie images is completely possible, just make sure to put [this file](https://raw.githubusercontent.com/birdslikewires/openframe-linux/refs/heads/main/overlay-debian-trixie/etc/kernel/postinst.d/openframe-grub-update) in your `/etc/kernel/postinst.d` directory otherwise your `grub.cfg` file won't be updated to use it.

There's only enough space on the `/boot` partition to support two simultaneously installed kernel versions, so please remember to do a `sudo apt autoremove` once you've confirmed the new kernel is installed and working.

You might get away with using these packages with earlier Debian or Ubuntu releases too, though we build within a Trixie container with that toolchain, so your mileage may vary.


## The firmware hub module (fh)

`fh/` is the driver for the OpenFrame's EFI flash chip, built into every kernel package as a
module: `/dev/fh` reads the chip (and writes it when loaded with `writable=1`), `/dev/fhp` programs
without erasing. NVRAM and the boot block are refused unless `unprotect=1` is given too. Its write
guards are tested against a fake chip before each build. See [fh/README.md](fh/README.md); the
firmware itself is [openframe-firmware](https://github.com/birdslikewires/openframe-firmware).

## The Crystal HD driver (crystalhd)

`crystalhd/` is the driver for Broadcom's Crystal HD video decoder cards, which an OpenFrame 2 can take
in its mini PCIe slot. It's built into every kernel package as a staging module and loads by itself
when the card is fitted. The library, firmware and player it works with are in the
`openframe-crystalhd` package from [openframe-linux](https://github.com/birdslikewires/openframe-linux).
See [crystalhd/README.md](crystalhd/README.md) for where it comes from and what we changed.

## Patches

The patches include a modified verison of Andrew de Quincey's OpenFrame backlight driver, a pin tweak which enables line output switching on the STAC9202 audio IC inside the OpenFrame 1 (it only touches that codec, so the OpenFrame 2's IDT codec is left alone), the Atom Z5xx's current microcode no longer being reported as old, the OpenFrame's LCD panel driven at 60 Hz instead of the 103 Hz the graphics driver worked out from the firmware's settings, a couple of harmless boot messages silenced, and a driver for the OpenFrame 1's light sensor (`openframe-als`), which publishes its reading as `in_illuminance_raw` under `/sys/bus/iio/devices/`. Nothing describes the sensor to the kernel, so userspace creates it (openframe-scripts does, on an OpenFrame 1): `echo openframe-als 0x34 > /sys/bus/i2c/devices/i2c-0/new_device`.

The OpenFrame 2's Wi-Fi card (BCM43225, `brcmsmac`) is set to send on one spatial stream while still receiving on two: its two-stream transmissions mostly fail, and the link stalls. `brcmsmac.tx_streams=2` on the kernel command line puts the driver's own behaviour back. The driver's notes about features it doesn't implement, and its associated/disassociated notices, are demoted from errors to debug messages so they no longer appear on screen during boot and shutdown.

On a Sharp or Samsung panel, which OpenBeak's firmware names in an SMBIOS OEM string (`Panel: Sharp`, `Panel: Samsung`), the graphics driver starts with the colour correction the OpenFrame's interface makes for it (white warmer, greys less blue), so the console and the boot splash match the interface from the first modeset; the interface then sets the owner's own. The backlight driver keeps the level the firmware left rather than going to full as it loads, so a firmware that starts the panel dim keeps it dim until of-backlight sets the room's level.

A fix for HDA patch files whose codec IDs have the top bit set was carried here until it went upstream, by way of Andy's first kernel patch: it's in mainline from 7.4-rc3 (`fda103c1432f`, so Linux 7.4) and in 6.18 from 6.18.66, so it's no longer one of ours.

The backlight patch relies on `acpi_backlight=vendor` on the kernel command line (as openframe-linux sets it) to stop the gma500 driver registering a backlight of its own, which this panel can't use.

Apply to the kernel source like this:

	patch -p1 -d linux-version < patchfile

There's also a `.config` file to get you started. If the version has changed it's best practice to do:

	make olddefconfig
	
Which will bring that .config file up to date with the latest defaults. Then you can:

	make menuconfig
	
To apply any changes you would like to make in a graphical interface.

## Testing, then releasing

Every 6 hours `check.yml` looks for a new 6.18 kernel on kernel.org and builds it. A build
publishes to kernel.openbeak.net's **testing** suite (`trixie-testing`) only, as a GitHub
pre-release, and opens or updates the *Waiting in testing* issue, as OpenBeak's other repositories do (`ci/testing-issue.sh`), assigned to the repository's owner. GitHub sends it to the app and by email. It lists what's waiting, the `News:` notes of the commits since the released kernel was built (`ci/news.sh`, published beside the pool as the image's `news/<package>.news`, which the interface's Updates tab also shows), and what to check (`ci/testing-checks.md`); its comment links upstream's ChangeLogs since the released kernel. openframe-linux builds an image with the kernel and keeps it as an artifact.

Test units (OpenFrames whose `OF-BOOT/settings/test.txt` says `testing=yes`) install it overnight.
Everyone else stays on the released kernel until **ok** is the reply to the issue (just the word):
`promote.yml` then moves it to the released suite (`trixie`, and closes the issue: a kernel published after the reply has an issue of its own, and one published before it replaces the issue, so an ok only ever releases the kernel that was there to test), makes its GitHub release the latest,
and has openframe-linux publish the image it tested as its latest release. **no** closes the
issue and keeps it back. `ci/apt-suite.sh` does the repository's part, and
`tests/test_apt_suite.sh` tests it before every publish.

A test kernel is `build.yml` run by hand with **publish** off. Its packages, source and a note of the build are kept with the run for 14 days, for trying on a unit (`gh run download <run ID>`), and no OpenFrame gets it from apt. Once it's been tried, run `build.yml` again with the same kernel version and the test run's ID as **from_run**, and it publishes those very packages to testing, as above, without building them again. It refuses a test kernel built with **config_set** (a trial, not the configuration that ships), one for another version, and one whose revision is no longer above the apt repository's.

## Building

### The GitHub Way

Just fork this repository and you should inherit your own build system. The files live in `.github/workflows` and the magic happens behind the Actions tab. We build in a Debian Trixie container.

### The Self-Hosted Way

You'll need a 32-bit i686 build environment, which can be achieved with a chroot on 64-bit systems. The [Build Environment](https://github.com/birdslikewires/openframe-linux?tab=readme-ov-file#build-environment) setup instructions from my [openframe-linux](https://github.com/birdslikewires/openframe-linux) repo will help you there.

Once you have everything together, compile kernel versions 6.2 and below with:

	make -j`nproc` deb-pkg

For reasons undiscovered, kernel versions 6.3 and above require:

	make -j`nproc` bindeb-pkg

This will compile the kernel and generate the .deb packages.

## Licence

Everything here is under the GNU General Public License version 2 (see [LICENSE](LICENSE)), the
Linux kernel's licence: the patches and config change the kernel, and `fh`, `crystalhd` and the
test module in `experiments/` are kernel modules. `crystalhd` comes from Broadcom's GPL driver by way
of [birdslikewires/crystalhd](https://github.com/birdslikewires/crystalhd) and keeps its own
notices. The build workflow is under the same licence, so the repository has just the one.
