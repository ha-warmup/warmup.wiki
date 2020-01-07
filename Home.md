Welcome to the warmup wiki!

Check out what pages are here, look on the right-hand side menu.

We'll put a more friendly home page here eventually, but for now...

# About the devices

## Initial device configuration

The Warmup 4IE series thermostat may be registered with a cloud service 
using it's Device Number, based on its MAC Address. 
The cloud service may be accessed at https://my.warmup.com 
and there are Apple and Google apps called `MyHeating by Warmup`

The vendor's product support page for the 4IE is https://warmupedia.warmup.com/products/4ie-smart-wifi-thermostat/

## Vendor API

We do not currently have any clear documentation on the API, 
just what can be inferred from the historical software mentioned below. 

We have no current commercial information to indicate the likelihood of the vendor 
supporting or stymying our integration efforts at this time. 
However when the original developer `alyc100` [announced their SmartThings Warmup4ie integration](https://community.smartthings.com/t/beta-warmup-connect-warmup-4ie-wifi-thermostat/68296) 
they stated that the then Head of Warmup Smart Division, [Michael Hollins](https://www.linkedin.com/in/michaelhollins/) 
had been very helpful in providing the API documentation required. 

## Global availability of products?

In an [HA Community post](https://community.home-assistant.io/t/compatibility-with-warmup/35566/5) 
it was suggested that Warmup is mainly used in the UK. 
Although Warmup Plc is a UK based company, according to their [company reports](https://beta.companieshouse.gov.uk/company/02955213/filing-history) 
international revenue was 40% of their business in 2018 
and they run a branch in Germany called [Warmup Heizsysteme](https://www.warmupdeutschland.de/).
In North America they have agreements with Warmup Inc in Danbury, CT, which has been [on Twitter](https://twitter.com/warmup_namerica/) since 2010, and [Warmup Inc Toronto](https://www.warmup.ca/).
The company claims a presence in 60 countries 
but perhaps the HA community will give some idea about how widely their products are actually used. 

# About the software

_(This might be starting to turn into a roadmap already)_

## Architectural introduction

There are (or will be) 3 different forms of this software:

* a custom_component called `warmup_cc`
* a Home Assistant integrated component called `warmup`
* a Python Package called `warmup4ie`

### Historically

This software is derived from https://github.com/alex-0103/warmup4IE Home Assistant Custom Component 
that was inspired by https://github.com/alyc100/SmartThingsPublic/blob/master/devicetypes/alyc100/warmup-4ie.src/warmup-4ie.groovy SmartThings Integration

### Custom Component

This is the way this current project operates, because it is simplest for us 
if the user has to perform the installation themselves. 

#### HACS inclusion?

We should consider what might be involved in incorporating this project into [HACS](https://hacs.xyz/docs/publish/integration)
although there is a risk that this would detract from full integration as below.

### HA Integrated Component

Work has begun to investigate how to do this, 
based on the Developer Documentation
and an initial [scaffold has been generated]() to investigate the next steps.

We need to understand how we will be informed of potentially breaking changes by the upstream developers

You may be interested to read about [how the terminology in HA has shifted] and also bear in mind [the impact of 'Simple Mode' on integrations](https://developers.home-assistant.io/blog/2019/10/05/simple-mode.html#integration-requirements) in the future.

### warmup4ie pypi package

As of 6 Jan 2020:

* this package https://pypi.org/project/warmup4ie/ stands at v 1.5 based off @alex0103 repo

The only other python code for Warmup mentioning the 4ie device is:

1. https://github.com/alyc100/SmartThingsPublic/blob/master/devicetypes/alyc100/warmup-4ie.src/warmup-4ie.groovy
2. https://github.com/lkollar/pywarmup/blob/master/src/pywarmup/api.py
3. https://github.com/ha-warmup/warmup/blob/master/warmup_cc/warmup4ie/warmup4ie.py

(and 3 has its historical forks going back to alex0103 repo)

We should evaluate:

* how important a core python package is to any wider community, 
* how much commonality there would be between implementations for different environments
* and whether to apply the effort into developing and maintaining it

**Update**: If we are to develop a formal Integration for Home Assistant then we **MUST** `move the protocol specific code API code into a standalone Python library and publish it to PyPI` [because *'thems is the rules'*](https://developers.home-assistant.io/docs/en/api_lib_index.html)