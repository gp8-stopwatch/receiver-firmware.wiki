# Display types
## 7 segment LCDs (custom)
* There's a lot on Alibaba (all supposed to be customized), while off the shelf ones are more expensive (but available at regular brokers like Mouser).
### Theory
[Daves video 1](https://www.youtube.com/watch?v=mo4_5vG8bbU), [Microchip app note AN658](https://www.microchip.com/en-us/application-notes/an658)
* **Metal pins** (cheapest [see this](https://youtu.be/ZYvxgl-9tNM?list=PLvOlSehNtuHvmK-VGcZ33ZuATmcNB8tvH&t=208)) / flex cable (FPC) / elastometric (zebra strip).
* Static (direct drive - only 1 common layer, waveform has 2 levels 0 & Vdd. **Best contrast over temp. range**) / multiplexed (lower number of pins, 3-4 common layers. 1/3, 1/4).
* Reflective, **Transflective**, Transmissive. (AN658 says Transflective & positive for sun & night)
* **Positive** / negative
* Voltage (**3V3**)
* Backlight
* **Passive** / active
  * TN, STN (better contrast), FSTN (better still), Double STN (even better).
* Driver (built in / external)
  * With driver: COG (chip on glass. cost x2.5, tooling x6 (EEVBlog video 10044)), COB (chip ion board?), COP (chip on plastic), Tab flex (chip on flex cost x1.5, tooling x1.3)

### Costs
The best estimate by far comes from [here](https://youtu.be/ZYvxgl-9tNM?list=PLvOlSehNtuHvmK-VGcZ33ZuATmcNB8tvH&t=208) but still, it was for a 1000 units.


## Graphic LCD
COGs are genraly more expensive than 7 segment (comparing on the same site eg. on Alibaba) but give much more flexibility.
* https://www.mouser.pl/ProductDetail/Displaytech/64128MX-FC-BW-3?qs=zkctU4NzKYdhbOs2IIoRDA%3D%3D
* https://kamami.pl/en/cog-displays/179272-lcd-ag-c128064a-fiw-kw-e6.html 
* [TSG12864-1186-FFDLWS](https://www.tslcd.com/tsd-standard-cog-fstn-128x64-mono-lcd-module-with-metal-pin_p371.html), (manufacturer) [Alibaba link](https://www.alibaba.com/product-detail/128-64-Mono-Graphic-positive-FSTN_60804578210.html?spm=a2700.details.0.0.79c39fb3RXuugI)
* [TSG12864I](https://www.tslcd.com/128x64-dots-cog-lcd_p32.html)
* [TSG12864K1](https://www.tslcd.com/fstn-128x64-cog-lcd_p30.html)
* Generally speaking there's a lot of stuff like [this](https://www.aliexpress.com/item/4000405795974.html) on Aliexpress, but they are very hard to find.

## 7 segment LEDs
Cheap off the shelf option, but problems in sunlight. Especially when lower end LEDs are used. The "premium" ones (like the [original one](https://pl.farnell.com/kingbright/sa56-11surkwa/display-led-0-56-red-anode/dp/2314245) are very expensive (7.06 PLN net for 10).