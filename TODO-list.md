## Interrupt driver
* Verify that wake-capable interrupts are not masked
* Switch IRQ domain from legacy to linear as soon as all drivers are cleaned

## Clocks driver
* Remove useless locking
* Add pll0_half?

## TCU clocks driver
* Using clocks for timers is OK; using clocks for counters is not.
	 We don't want the parentness here, the two can be enabled/disabled
	 independently, otherwise some drivers (PWM) will have problems.

## PWM
* Driver broken again when switching to use TCU clocks

## clocksource
* ~~Uses clk_prepare_enable / clk_disable_unprepare in an interrupt context,
  which is dangerous. It should not prepare/unprepare in interrupt handlers.~~

## RTC
* ~~Use device_property_read_u32 instead of of_property_read_u32~~
* Set the rate at which the RTC counts: if it is off, even by a huge factor, the kernel doesn't correct it at the moment.

## pinctrl
* Figure out suspend/resume. It is the only driver that prevents a working suspend/resume.
* Impossible to configure the bias setting of pins configured for GPIO.
* In jz4780_pinctrl_parse_dt_pincfg(), maybe it would be easier to just parse all the configs as-is and check for supported / not supported when applying them. If a non-supported config argument occurs when parsing the device tree, it would be good to warn and continue instead of abort.
* In jz4780_pinconf_set(), if an unsupported config is encountered, it returns ENOTSUPP immediately. I think it would be better to either reject all configs and make no changes if an unsupported config is found, or apply all supported configs and return -ENOTSUPP if there was one or more unsupported config.  
  There is no documentation that states what the correct behavior is and different drivers do different things :(  
  The situation I (mth) encountered is that a supported config followed by an unsupported one was applied, while if I changed the order the supported config was not applied, which was very confusing.

## serial
* Early console setup does not work.
  When commenting the full content of ingenic_early_console_setup to keep UBIBoot's configuration, the early console works.

## sound codec
* ~~Use device_property_read_u32 instead of of_property_read_u32.~~

## gcw0 sound card
* ~~Remove hardcoded GPIO numbers; obtain them from device tree.~~
* Try to find why Timidity sometimes crashes ALSA since we moved to the upstream I2S code.

## ADC
* The driver configures the frequency of the "adc" clock itself. Maybe we should use a custom clock there.
* Can we merge our changes into jz4740-adc instead of having a separate driver?

## musb
* ~~Use an external PHY.~~
* ~~Remove all dependency on CPM header.~~
* Read the board data from device tree.

## rumble
* Switch from using pwm-haptic to using pwm-regulator + regulator-haptic.
* SDL2 input tester rumbles on startup (probably PWM issue).

## g-sensor
* Find why sometimes it doesn't probe.

## VPU
* Convert to device tree.
* ~~Either fix it, or drop it.~~

## galcore
* ~~Use it as a platform driver.  
  This would allow passing an actual struct device to dma_sync_single_for_device() instead of NULL (which breaks DMA_API_DEBUG).~~
* Remove ingenic-specific hacks.
* ~~Get the clock from device tree.~~

## USB/DC charger
* Probe from devicetree, if possible.
  (before, it was not possible to have two chargers connected to the same battery, but maybe this changed)

## MMC
* Nebuleon sometimes got read errors on external SD slot with known good card, other times it worked fine.

## WiFi
* Mainline driver rtl8192cu hangs when disconnecting or rebooting. Strangely, rmmod works fine.
* Mainline driver rtl8xxxu fails to start firmware, but might work if we update firmware image in the rootfs: there is new firmware and its commit mentions the new driver.
* We can probably fall back on the non-mainline driver, but that code is a mess, so if mainline works that would be preferred.

## Board
* ~~Probe everything from devicetree, except from linkdev and the LCD panel driver.~~
* Drop all jz4770 specific includes.
* Merge with the jz4740 tree.