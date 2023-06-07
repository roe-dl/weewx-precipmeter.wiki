
![grafik](https://github.com/roe-dl/weewx-precipmeter/assets/73126506/ef6ed79a-f4c1-49c7-acd4-1d7e064055d0)


## Preface

Besides providing the readings of the disdrometer as WeeWX observation types, the weather code, rain rate, and rain amount are stored to an additional thread specific database. While this database is different than WeeWX databases, you can configure WeeWX to read it and present its data in skins. This example explains how to do it.

WeeWX saves data within a static interval, called the archive interval. You can have a mix of weather conditions during one archive interval. The thread database saves the start and end timestamps of the weather conditions. If the weather condition changes, a new record is added to the database. The interval is variable.

To display the weather code symbols you need `weathercodes.py` from [weewx-DWD](https://github.com/roe-dl/weewx-DWD). It provides the `$presentweather` tag used in this example.

## Settings in `weewx.conf`

This example assumes you have an OTT Parsivel<sup>2</sup> disdrometer. You can easily adjust it to other disdrometers.

Add the thread database reference to `weewx.conf` as follows:

```
[DataBindings]
    ...
    [[ott_binding]]
        database = ott_sqlite
        table_name = archive
        manager = weewx.manager.Manager
        schema = user.precipmeter.weatherconditionschema 

[Databases]
    ...
    [[ott_sqlite]]
        database_name = PrecipMeter-Parsivel2.sdb
        database_type = SQLite

[PrecipMeter]
    ...
    [[Parsivel2]]
        ...
```

The second part of the `database_name` needs to be the same as the subsection name for the device.

## Skin template

This template is suitable for the Belchertown skin environment. For other skins, adjust the `#include` statements.

Set `$binding` to the name of the database binding, `$day_delta` to the amount of the days you want to include in the table, and `$prefix` to the prefix set for the device. 

```
#errorCatcher Echo
#encoding UTF-8
#from weewx.units import ValueTuple, ValueHelper
#set $binding='ott_binding'
#set $day_delta=30
#set $prefix='ott'

#include "header.html.tmpl"

<style>
.dark svg .wwblack {
    stroke:white;
}
.light svg .wwblack {
    stroke:black;
}
.weewx td { 
    padding-left: 0.25em;
    padding-right: 0.25em;
}
.weewx th {
    padding-left: 0.25em;
    padding-rigth: 0.25em;
}
</style>

  <div class="site-inner">

    #include "page-header.inc"

    <main class="content">  
      <article class="weewx repords" itemscope itemtype="https://schema.org/CreativeWork">

<div class="entry-content about-outer" itemprop="text">
                
<div class="row" style="margin-top:1em">
  <div class="col-xs-12">
    <h2>Distrometer</h2>
    <p>
      Die Tabelle zeigt die vom Ott Hydromet Parsivel<sup>2</sup>
      erfaßten Wetterzustände der letzten $day_delta Tage.
    </p>
  </div>
  <div class="col-xs-12">
    <table class="table-striped">
      <tr>
        <th>Zeitstempel</th>
        <th>Beginn</th>
        <th>Niederschlagsbeginn</th>
        <th>Dauer</th>
        <th>ww</th>
        <th>w<sub>a</sub>w<sub>a</sub></th>
        <th>w'w'</th>
        <th>Intensität</td>
      </tr>
      <tr>
        <td><code>dateTime</code></td>
        <td><code>presentweatherStart</code></td>
        <td><code>precipitationStart</code></td>
        <td><code>presentweatherTime</code></td>
        <td><code>ww</code>&nbsp;&nbsp;</td>
        <td><code>wawa</code></td>
        <td><code>METAR</code></td>
        <td><code>rainRate</code></td>
      </tr>
      #set $prevpstart=None
      #set $prevpend=None
      #for $ii in $span(data_binding=$binding,day_delta=$day_delta).records
      #if $prevpstart is not None and $ii.precipitationStart.raw is None
      #set $pdur=$prevpend-$prevpstart
      #set $pdur_vh=ValueHelper(ValueTuple($pdur,'second','group_deltatime'),formatter=$station.formatter)
      #set $pend_vh=ValueHelper(ValueTuple($prevpend,'unix_epoch','group_time'),formatter=$station.formatter)
      <tr>
        <td>$pend_vh.format("%d.%m.%Y&nbsp;%H:%M")</td>
        <td colspan="2" style="text-align:right">Gesamtniederschlagsdauer</td>
        <td>$pdur_vh.minute</td>
        <td colspan="4"></td>
      </tr>
      #end if
      <tr>
        <td>$ii.dateTime.format("%d.%m.%Y&nbsp;%H:%M")</td>
        <td>$ii.presentweatherStart.format("%d.%m.%Y %H:%M")</td>
        <td>$ii.precipitationStart.format("%d.%m.%Y %H:%M",None_string="&mdash;")</td>
        <td>$ii.presentweatherTime.minute</td>
        <td>
          $ii.ww.format("%02d",add_label=False)
          <span style="position:relative;top:4px">$presentweather(ww=$ii.ww).wmo_symbol(width="22")</span>
        </td>
        <td>
          $ii.wawa.format("%02d",add_label=False)
          <span style="position:relative;top:4px">$presentweather(wawa=$ii.wawa).wmo_symbol(width="22")</span>
        </td>
        <td>$ii.METAR.raw</td>
        <td>$ii.rainRate.format("%.3f")</td>
      </tr>
      #set $prevpstart=$ii.precipitationStart.raw
      #set $prevpend=$ii.dateTime.raw
      #end for
      #if $prevpstart is not None and $current.precipitationStart.raw is None
      #set $pdur=$prevpend-$prevpstart
      #set $pdur_vh=ValueHelper(ValueTuple($pdur,'second','group_deltatime'),formatter=$station.formatter)
      #set $pend_vh=ValueHelper(ValueTuple($prevpend,'unix_epoch','group_time'),formatter=$station.formatter)
      <tr>
        <td>$pend_vh.format("%d.%m.%Y&nbsp;%H:%M")</td>
        <td colspan="2" style="text-align:right">Gesamtniederschlagsdauer</td>
        <td>$pdur_vh.minute</td>
        <td colspan="4"></td>
      </tr>
      #end if
      #set $history=$getVar('current.'+$prefix+'History').raw
      #if $len($history)>0
      #set $start=ValueHelper(ValueTuple($history[-1][0],'unix_epoch','group_time'),formatter=$station.formatter)
      #set $precipstart=ValueHelper(ValueTuple($history[-1][4],'unix_epoch','group_time'),formatter=$station.formatter)
      #set $duration=ValueHelper(ValueTuple($history[-1][1]-$history[-1][0],'second','group_deltatime'),formatter=$station.formatter)
      #set $current_ww=ValueHelper(ValueTuple($history[-1][2],'byte','group_wmo_ww'),formatter=$station.formatter)
      #set $current_wawa=ValueHelper(ValueTuple($history[-1][3],'byte','group_wmo_wawa'),formatter=$station.formatter)
      #if $history[-1][9]>0
      #set $current_rainRate=$history[-1][8]/$history[-1][9]
      #else
      #set $current_rainRate=None
      #end if
      #set $current_rainRate=ValueHelper(ValueTuple($current_rainRate,'mm_per_hour','group_rainrate'),formatter=$station.formatter)
      <tr>
        <td>noch andauernd</td>
        <td>$start.format("%d.%m.%Y %H:%M")</td>
        <td>$precipstart.format("%d.%m.%Y %H:%M",None_string="&mdash;")</td>
        <td>$duration.minute</td>
        <td>
          $current_ww.format("%02d",add_label=False)
          <span style="position:relative;top:4px">$presentweather(ww=$current_ww).wmo_symbol(width="22")</span>
        </td>
        <td>
          $current_wawa.format("%02d",add_label=False)
          <span style="position:relative;top:4px">$presentweather(wawa=$current_wawa).wmo_symbol(width="22")</span>
        </td>
        <td>$getVar('current.'+$prefix+'METAR').raw</td>
        <td>$current_rainRate.format("%.3f")</td>
      </tr>
      #end if
    </table>
  </div>
</div>

</div>

      </article>
    </main>

  </div>


#include "footer.html.tmpl"

```
