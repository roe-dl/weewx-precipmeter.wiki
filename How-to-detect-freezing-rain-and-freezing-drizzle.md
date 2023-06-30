<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/weathericons/freezingrain.svg" width="100px" alt="freezing rain" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa54.svg" width="60px" alt="light freezing drizzle" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa55.svg" width="60px" alt="moderate freezing drizzle" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa56.svg" width="60px" alt="heavy freezing drizzle" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/weathericons/freezingrain2.svg" width="100px" alt="freezing rain" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa64.svg" width="60px" alt="light freezing rain" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa65.svg" width="60px" alt="moderate freezing rain" />
<img src="https://raw.githubusercontent.com/roe-dl/weathericons/master/wawa-colored/wmo4680_wawa66.svg" width="60px" alt="heavy freezing rain" />
<img src="https://upload.wikimedia.org/wikipedia/commons/a/af/Bild_111_-_Schleudergefahr%2C_StVO_DDR_1977.svg" width="100px" alt="Traffic sign Schleudergefahr" />

## Preface

Freezing precipitation is a very dangerous weather situation. It can cause major accidents, especially in traffic. So it is important to know about it. A disdrometer cannot detect freezing rain as it is still rain what passes the detecting area of the device. 

## Hardware

There are devices available in the market to detect freezing precipitation. They consist of an oscillating rod that is exposed to the weather. If the rain freezes on the surface of the rod, the frequency changes. That change is detected. When the measuring time has passed a heater removes the ice from the rod, and the measuring cycle starts all again.

Such devices are very expensive, and even the governmental weather services do not generally use them.

## Software

The means to detect freezing precipitation in software is to put the readings of different observation types together to get an estimate if the rain or drizzle is freezing or not.

This extension implements a rule called "frost indicator", defined by the German Weather Service DWD. If it rains or drizzles and the frost indicator is ON, freezing precipitation is assumed.

### Frost indicator

The following table is processed top-down. The first rule that is met wins.

air temp 2m | air temp 5cm | soil temp 5cm | frost indicator
------------|--------------|---------------|----------------
&lt;0°C    |    &lt;0°C      |     any       |     ON
any     |     any      |    &lt;-0,5°C    |     ON
other   |    other     |     other     |     OFF
n/a   |    &ge;0°C     |   n/a     |   n/a
&ge;0°C    |   n/a    |   n/a     |   n/a
n/a   |   n/a    |   n/a     |   n/a

## References

* Wikimedia Commons: [Traffic sign Schleudergefahr](https://commons.wikimedia.org/wiki/File:Bild_111_-_Schleudergefahr,_StVO_DDR_1977.svg?uselang=de)
