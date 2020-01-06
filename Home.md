Welcome to the warmup wiki!

Check out what pages are here, look on the right-hand side menu.

We'll put a more friendly home page here eventually, but for now...

## Architectural introduction

This software is derived from https://github.com/alex-0103/warmup4IE that was inspired by https://github.com/alyc100/SmartThingsPublic/blob/master/devicetypes/alyc100/warmup-4ie.src/warmup-4ie.groovy

There are 3 different forms:

* a custom_component called `warmup_cc`
* a Home Assistant integrated component called `warmup`
* a Python Package called `warmup4ie`

The Warmup 4IE series thermostat may be registered with a cloud service 
using it's Device Number, based on its MAC Address. 
The cloud service may be accessed at https://my.warmup.com 
and there are Apple and Google apps called `MyHeating by Warmup`

The vendor's product support page for the 4IE is https://warmupedia.warmup.com/products/4ie-smart-wifi-thermostat/

### warmup4ie pypi package

As of 6 Jan 2020:

* this package https://pypi.org/project/warmup4ie/ stands at v 1.5 based off @alex0103 repo

The only other python code for Warmup mentioning the 4ie device is:

1. https://github.com/alyc100/SmartThingsPublic/blob/master/devicetypes/alyc100/warmup-4ie.src/warmup-4ie.groovy
2. https://github.com/lkollar/pywarmup/blob/master/src/pywarmup/api.py
3. https://github.com/ha-warmup/warmup/blob/master/warmup_cc/warmup4ie/warmup4ie.py

We should evaluate how important a core python package is to any wider community, and whether to apply the effort into developing and maintaining it