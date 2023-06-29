Disdrometers report the weather condition at the time of measurement. They do not care about past weather. On the other hand, the WMO tables 4677 and 4680 include codes about weather conditions that occured within the last hour but not at the time of measurement. So there is some postprocessing required within this extension to get those codes. The official weather services do so as well.

## Algorithm

Each device thread maintains a list of readings of the last hour. Every time a new data telegram arrives, the list is updated and then processed. 
* If the weather condition changed (different code) a new element is appended to the list. 
* If the weather condition persists (same code as before) the last element is updated.
* If the weather condition of the first element of the list **ended** more than one hour ago, this element is removed from the list.

After that the overall duration of each weather condition (this time independently of intensity) is calculated. The total duration of precipitation is calculated as well.

The derived weather condition code then is:
* if the device actually reports precipitation or the precipitation ended more than one hour ago, the code the device sended
* if the device actually reports no precipition and the precipitation within the last hour
  * was heavy and lasted for at least 150 seconds or
  * was moderate and lasted for at least 300 seconds or
  * was light and lasted for at least 450 seconds
  then a code in the range of 20 to 29
* otherwise 00

## References

* Deutscher Wetterdienst: [Vorschriften und Betriebsunterlagen Nr. 2 (VuB2). Wetterschlüsselhandbuch. Binäre Schlüssel (BUFR).](https://www.dwd.de/DE/leistungen/pbfb_verlag_vub/pdf_einzelbaende/vub_2_binaer_barrierefrei.pdf?__blob=publicationFile&v=4) 7. Ausgabe. Offenbach am Main, April 2022. page 259