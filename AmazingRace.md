# Todo
* ~~Attach handles~~ 
* Install cables to Inverter
* ~~Install battery selector~~
* install oil pump
* Install inverter shorepower switch
* Install as current meter
* Install dc current meter
* ~~Install water seperator~~
* Install diesel Heater
* Install vent on septic tank
* Install valve on septic
* ~~Install Faucet Bathroom~~
* Install outlets on ventilation
* Install amplifier
* Install speakers
* Connect aft navigation light
* Install outlet for Oven
* Install fan for oven
* Install Sonoff power meter
* ~~Install oven~~
* Change bathroom floor
* Oil bamboo
* Install drain in bathroom
* Install buttons for toilet
* ~~Check dehumidifier~~
* Install pipe from dehumidifier
* connect water to faucet
* Install spare outlet below dishwasher
* Install trim around dishwasher
* Fix gasket around door
* Program ceiling light
* Make bed in aft
* Install styrofoam wall in back
* Install hatches
* Fix Stanchions 
* Install Targa
* Install windows
* Insulate ceiling
* Install bamboo in ceiling
* Install dual battery panel
* Install TV cast
* Install water separator
* Install bimini
* Fix spinnaker boom
* Fix kicker boom
* Wash ropes
* Install led navigation light


# To Buy
* ~~Backing Oven |120Eur|https://www.saturn.de/de/product/_gastroback-42814-design-bistro-ofen-bake-grill-2478328.html|~~
* New hatch
* Aluminium Profiles
* Decking
* Bamboo Ceiling
* ~~Ceiling insulation |130 EUR|https://www.ebay.de/itm/Kaiflex-10m-selbstklebend-10mm-w-Armaflex-Aeroflex-10-Meter/351978250063?_trkparms=aid%3D555018%26algo%3DPL.SIM%26ao%3D1%26asc%3D60275%26meid%3Da3d2004d95774d35a1decf912d84b594%26pid%3D100005%26rk%3D6%26rkt%3D12%26mehot%3Dag%26sd%3D143251212892%26itm%3D351978250063%26pmt%3D1%26noa%3D0%26pg%3D2047675&_trksid=p2047675.c100005.m1851|~~


# Window
https://svviolethour.com/2020/01/21/how-to-replace-frameless-acrylic-windows-on-a-boat/


# Bilge
![Bilge pump](https://github.com/skatun/boat/blob/master/AmazingRace/Documentation/Plumbing/pump.png)
A - Red B - Blue C - Black D - Green E -Yellow

# Septic

|Function|Valve 1|valve 2| Motor|Switch|
|---|---|---|---|---|
|Pee to ocean|Open|Closed|Toilet|Left|
|Shit to tank|Closed|Closed|Toilet|Right|
|Shit to ocean|Open|Open|Tank|Fuse|

![Toilet](https://github.com/skatun/boat/blob/master/AmazingRace/Documentation/Plumbing/Toilet.png)

https://tasmota.github.io/docs/devices/Sonoff-4CH-Pro/


### Tasmota setting for gray water tank
* SetOption114 1
* setoption1 1
* setoption13 1


# Insulation
https://diy.stackexchange.com/questions/97447/what-insulation-materials-for-converted-vans

# 230 V Fusebox
|Fuse #|Label|Pipe|Size|
|---|---|---|---|
|1|Main|A|16|
|2|Dishwasher|B|16|
|3|WaterHeater|C|16|
|4|Spare|D|6|
|5|Dehumidifier|E|10|
|6||F|3|
|7|Outlet Babord Kitchen|G|10|
|8||H|6|
|9||I|sail lid|3|
|10|big lids|J|3|
|11|Oven and Fridge|K|16|
|12|Lights|L|6|

# 12 V Fusebox
|Fuse #|Label|Pipe|
|---|---|---|
|1|Main|A|
|2|Toilet|B|
|3|Small pumps|C|
|4||D|
|5||E|
|6||F|
|7||G|
|8||H|
|9||I|
|10||J|
|11||K|
|12||L|

# Combined
## 12V
|Fuse #|Label|Pipe|
|---|---|---|
|1||A|
|2|Anchor winch|B|
|3|Autopilot|C|
|4|Solcelle|D|
|5|Wind turbine|E|
|6|GPS Antenna|F|
|7|Motor switch|G|
|8|Navigation Light|H|
|9|Light Targa|I|
|10|Diesel Heater|J|
|11|Media|K|
|12|Main|L|

## 230V
|Fuse #|Label|Pipe|Size|
|---|---|---|---|
|1|Main|A|16|
|2|Inverter Out|B|10|
|3|Inverter In|B|10|
|4|Ventilation Supply|C|10|
|5|Fusebox Front|D|16|
|6|Bedroom Starbord|E|16|
|7|Bedroom Port|F|16|
|8|Outlet Starbord|G|16|
|9|Outlet Port|H|16|
|10|Outside Outlet|I|16|
|11||J|16|
|12||K|16|


# Motor

# Media
https://www.aliexpress.com/item/1005001372935731.html?spm=a2g0o.order_list.order_list_main.5.63461802n5E2UQ
https://www.aliexpress.com/item/1005003527516765.html?spm=a2g0o.order_list.order_list_main.10.63461802n5E2UQ
https://www.aliexpress.com/item/1005001593655307.html?spm=a2g0o.order_list.order_list_main.20.63461802n5E2UQ
https://www.aliexpress.com/item/32884799945.html?spm=a2g0o.order_list.order_list_main.99.63461802n5E2UQ
https://www.aliexpress.com/item/1005002234737399.html?spm=a2g0o.order_list.order_list_main.89.63461802n5E2UQ
https://www.aliexpress.com/item/4000631332106.html?spm=a2g0o.order_list.order_list_main.124.63461802n5E2UQ
https://www.aliexpress.com/item/32751659343.html?spm=a2g0o.order_list.order_list_main.129.63461802n5E2UQ

|Channel|Source|
|----|------|
|1   |Alexa|
|2   |TV   |
|3   |Aux  | 

|Channel|Source|
|----|------|
|1   |Mira|
|2   |HDMI AUX   |
|3   |Google Chrome Cast | 
|4   |Free |

# Openhabian
MasterUser: oh_boat pwd:hollywood

http://openhabian:8080/basicui/app?sitemap=amazingRace
http://openhabian:8080/basicui/app?sitemap=amazingRaceAdmin

