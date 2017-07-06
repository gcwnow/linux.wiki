| Name | Share code with OD 2014.08? | Upstream? | Notes |
| - | - | - | - |
| IRQ controller | No (new driver) | 4.12 | Patches pending |
| CGU Clocks | No (new driver) | 4.14 |
| TCU IRQ controller | No (new driver) | 4.14 |
| TCU Clocks | No (new driver) | 4.14 |
| TCU Timers | No (new driver) | 4.14 |
| OS Timer | Yes | 4.14 |
| PWM driver | Yes | mostly upstream | Patches pending for 4.14 |
| Watchdog driver | Yes | mostly upstream | HW reboot support in 4.14 |
| RTC driver | Yes | upstream |
| Pinctrl driver | No (new driver) | 4.13 |
| GPIO driver | No (new driver) | 4.13 |
| UART driver | Yes | 4.14 |
| MMC driver | No (switch to upstream driver) | mostly upstream | Patches pending for 4.14 |
| DMA driver | No (switch to upstream driver) | mostly upstream | Patches pending for 4.14 |
| Audio driver | No (switch to upstream driver) | upstream |
| Audio codec driver | Yes | Not ready |
| ADC driver | Yes | Different driver upstream | Work needed to adapt to the upstream driver |
| Battery driver | Yes | TODO |
| Joystick driver | Yes | TODO |
| G-sensor | Yes | Not upstreamable | Must rewrite the driver to use IIO + IIO to input gateway |
| I2C driver | No driver (uses GPIO) | upstream | A dedicated driver would be better, TODO |
| SPI driver | No driver (uses GPIO) | upstream | A dedicated driver would be better, TODO |
| Power controller | Yes | mostly upstream | Patches pending |
| GPU driver | Yes | Not upstreamable |
| Video driver | Yes | Not upstreamable |
| LCD panel driver | Yes | Not upstreamable |
| Backlight control | No driver (uses GPIO) | upstream |
| TV encoder | | | Not working |
| HDMI output | | | Not working |
| FM Radio | Yes | TODO |
| Rumble | No (switch to upstream driver) | upstream |
| USB internal bus | Yes | upstream |
| USB On-The-Go | Yes | | Working with issues
| Wi-Fi driver | Yes | | Different drivers upstream, to be tested
| VPU driver | | | Not working
| Video decoder driver | | | Not working
| JZ4770 platform support | No (switch to devicetree) | 4.13 | |
| Basic GCW Zero support | No (switch to devicetree) | 4.13 | |