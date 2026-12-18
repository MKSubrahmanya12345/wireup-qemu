# wireup-qemu

QEMU builds used by [WireUp](https://github.com/MKSubrahmanya12345/wireup-myagent) to run
classic ESP32 boards and Raspberry Pi boards as real emulated hardware.

Each build is Espressif's QEMU fork at the tag in `.github/workflows/build.yml` (`ESP_QEMU_TAG`)
with the patches in `patches/`, built for Linux (x86_64, aarch64), Windows (x86_64) and macOS
(x86_64, arm64) with the `xtensa-softmmu` and `aarch64-softmmu` targets and `qemu-img`.

| Patch | What it adds |
|---|---|
| `0001-esp32-gpio-inputs-pulls-interrupts.patch` | The classic ESP32 GPIO block: input pads, GPIO matrix registers, IO_MUX and RTC IO pull-ups and pull-downs, edge and level interrupts on the GPIO interrupt source. Pads can be driven from outside through the `wireup-drive` / `wireup-release` GPIO inputs and every pad level is reported on `wireup-level` (reachable over qtest). |
| `0002-bcm2835-gpio-events-pulls.patch` | The BCM2835 GPIO event detectors (GPEDS, GPREN, GPFEN, GPHEN, GPLEN, GPAREN, GPAFEN) and GPPUD pulls, with the GPIO interrupts wired to the interrupt controller, so Linux GPIO interrupts (gpiozero callbacks, `add_event_detect`) work. Pads can be driven through `wireup-drive` / `wireup-release`. |

The binaries report `wireup-<build>` in `--version`. QEMU is licensed under the GNU GPL v2;
the corresponding source of every release is the Espressif tag plus these patches.
