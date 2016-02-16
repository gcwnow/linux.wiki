Interrupt driver:
* Verify that wake-capable interrupts are not masked
* Switch IRQ domain from legacy to linear as soon as all drivers are cleaned

Clocks driver:
* Remove useless locking
* Add pll0_half?

TCU clocks driver:
* Using clocks for timers is OK; using clocks for counters is not.
	 We don't want the parentness here, the two can be enabled/disabled
	 independently, otherwise some drivers (PWM) will have problems.

PWM:
* Driver broken again when switching to use TCU clocks

clocksource:
* Uses clk_prepare_enable / clk_disable_unprepare in an interrupt context,
  which is dangerous. It should not prepare/unprepare in interrupt handlers.

RTC:
* Use device_property_read_u32 instead of of_property_read_u32

pinctrl:
* Figure out suspend/resume. It is the only driver that prevents a working suspend/resume.
* Impossible to configure the bias setting of pins configured for GPIO.

serial:
* Early console setup does not work.
  When commenting the full content of ingenic_early_console_setup to keep UBIBoot's configuration, the early console works.

sound codec:
* Use device_property_read_u32 instead of of_property_read_u32.

gcw0 sound card:
* Remove hardcoded GPIO numbers; obtain them from device tree.
* Try to find why Timidity sometimes crashes ALSA since we moved to the upstream I2S code.

ADC:
* The driver configures the frequency of the "adc" clock itself. Maybe we should use a custom clock there.

musb:
* Use an external PHY.
* Remove all dependency on CPM header.
* Read the board data from device tree.

rumble:
* Switch from using pwm-haptic to using pwm-regulator + regulator-haptic.

g-sensor:
* Find why sometimes it doesn't probe.

VPU:
* Convert to device tree.
* Either fix it, or drop it.

galcore:
* Use it as a platform driver.
* Remove ingenic-specific hacks.
* Get the clock from device tree.

USB/DC charger:
* Probe from devicetree, if possible.
  (before, it was not possible to have two chargers connected to the same battery, but maybe this changed)

Board:
* Probe everything from devicetree, except from linkdev and the LCD panel driver.
* Drop all jz4770 specific includes.
* Merge with the jz4740 tree.
