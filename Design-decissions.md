# Goals (in order of importance)
1. Low cost
1. 1 ms accuracy (receiver)

# 2023 few h brain storming ideas
## Main module
### General
  * stm32F072CB costs 23.65 (PLN wo VAT for 10)
  * We could refactor to:
    * MCU: [RP2040CT](https://pl.farnell.com/raspberry-pi/rp2040ct/mcu-32bit-133mhz-qfn-56/dp/3766082?st=rp2040) 4.11 (PLN wo VAT for 10). **Advantages**: cheap, [LCSC available](https://www.lcsc.com/product-detail/Microcontroller-Units-MCUs-MPUs-SOCs_Raspberry-Pi-RP2040_C2040.html), **2 cores**. Disadvantages: terrible power efficiency when shut down ([more than 180µA](https://forums.raspberrypi.com/viewtopic.php?t=316458)).
    * ~~FPGA [ICE40UL1K](https://pl.farnell.com/lattice-semiconductor/ice40ul1k-swg16itr/fpga-1mhz-wlcsp-16/dp/3864483?st=fpga) 8.58 (PLN wo VAT for 10).~~ Get
    * ADC [NCD98011](https://pl.farnell.com/on-semiconductor/ncd98011xmxtag/adc-sar-12bit-2msps-x2qfn-8/dp/3463949?st=adc) 5.10 (PLN wo VAT for 10). max 2 MSps, SPI output up to 32MHz. [LCSC 0, but at least in catalog](https://www.lcsc.com/product-detail/Analog-To-Digital-Converters-ADCs_onsemi-NCD98011XMXTAG_C895633.html).
    * Additionaly op-amp for IR receiver LED.
    * And this way I could implement more robust (and quicker) algorithm for trigger detection. FPGA would do everything time related, including the M-LVDS trigger reception.
  * Ditch the CAN, use only M-LVDS. Simpler hardware and software (is it?). ~~No termination switch.~~ still used for LVDS.
    * Replace [current LVDS](https://www.digikey.pl/en/products/detail/texas-instruments-(va)/SN65MLVD204ADR/5143197?utm_source=findchips&utm_medium=aggregator&utm_campaign=buynow) ~12.32 (PLN wo VAT for 10) with a cheaper one. Probably not very viable. [NBA3N200SDG is the cheapest on LCSC right now](https://www.lcsc.com/search?q=multipoint) although availability is 0.
  * Remove receiver from the main module. Only the small ones would then genrate a trigger. Thus the main module wouldn't need the FPGA, precise XO, ADC, opamp, nor a diode.
  * Move from multipoint LVDS to point to point LVDS.
    * Use 2 [drivers](https://www.lcsc.com/product-detail/LVDS-ICs_Diodes-Incorporated-PI90LV01TEX_C526732.html) and 2 [receivers](https://www.lcsc.com/product-detail/LVDS-ICs_Diodes-Incorporated-PI90LV02TEX_C445550.html) and 2 6p6pc sockets in the main unit (regular receiver). Use 1 of each in the micro. Advantages:
      * Much cheaper (for regular + micro set: ~12.32 * 2 = 24.64 vs 0.315 * 3 + 0.325 * 3 USD = ~8.34 PLN).
      * Point to point means longer cables because signal is amplified on every stop.
      * No termination switches.
      * Disadvantages:
      * More realestate occupied by the sockets.
      * Separate switch needed if more nodes required (unlikely).
      * Read "The Many Flavors of LVDS"
  * Display - the most expensive part. We could use LCD back again ([LCD-S601C71TR  one is OK](https://www.lumex.com/datasheet/LCD-S601C71TR) on [Arrow](https://www.arrow.com/en/products/lcd-s601c71tr/lumex?region=nac&utm_source=FindChips&utm_medium=Aggregator&utm_term=InvListing-Product&utm_content=Arrow-Region&utm_campaign=FindChips-2023) it's for 2.93  (USD wo VAT for 10))
    * Chinese LCD drivers are [virtually for free](https://www.lcsc.com/product-detail/span-style-background-color-ff0-LCD-span-Drivers_TM-Shenzhen-Titan-Micro-Elec-TM1621D-TA1901-A_C5337311.html).
    * Ideally split the design so the display portion could be easier to replace. Maybe some module?
  * SW : refactor to use Zephyr.
    * Implement software shutdown - I could get rid of the hardware switch and possibly one LDO? Because there're two!
### PCF8563 RTC
RTC is needed for timestamping the results stored in FLASH. External RTC because I'm going to cut the power off of MCU (high current in sleep modes) which would reset its internal RTC. Besides, [quick search shows](https://raspberrypi.stackexchange.com/questions/138346/how-to-give-the-on-chip-rtc-a-power-backup-in-raspberry-pi-pico) that RP's RTC can't be battery backup-ed. PCF8563 driver is available in Zephyr, lastly I'm using [Chinese clone that costs ~$0.3](https://www.lcsc.com/product-detail/Real-time-Clocks-RTC_IDCHIP-PCF8563_C5795601.html)

## Micro receiver
  * 1 ms accuracy only. ~56kHz carrier.
  * Current [STM32F042F6Px](https://pl.farnell.com/stmicroelectronics/stm32f042f6p6tr/mcu-32bit-48mhz-tssop-20/dp/3365486?st=stm32f042f6) 10.95 (PLN wo VAT for 10). In the new design I would have to replace it with the ~~FPGA~~ + ADC + op-amp and possibly some MCU as well.
* Write acompanying desktop program
* Make a webpage that shows the biggest strengths [Like Saleae](https://www.saleae.com/?gclid=CjwKCAjwgZCoBhBnEiwAz35RwnLTkcXd-RaQ38T5L-sqaYmEpH9DLgWYPCAepSx84PwYjjNR90XPJRoCkWkQAvD_BwE), or [like joulescope](https://www.joulescope.com/) - photos first. My documentation : https://doc.iwasz.com/docs/gp8-stopwatch/
* Protocol
  * Allready allows extensions. So lets keep that.
* Possible extensions
  * Attacheable WiFi / BLE / other protocols extension.
* Cases:
  * Smaller case for regular RC? Is that possible? Maybe same same size as TX (90% not possible).
* Go crowd-supply
* Unit test the trigger algorithm as this is the most difficult piece. Each layer (carrier detection / noise filtering / trigger decission) has to have their tests that can be populated with real data.
  * Make special logging receiver with ~~SD card slot~~ which would acquire this data, compress it and store in the FLASH IC (max 16MB) (not sure if thats possible).
* Soft button in TX -> eliminate 2 switches -> make PCB & case 1.5 times narrower (shorter print time).
* Stickers on the top

