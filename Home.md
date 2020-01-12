These wiki pages are to share knowledge amongst users developers 
and users of the Warmup Custom Component for Home Assistant.

On the right or the end of this page you should see links to other pages to check out.

# Using this project

The basic steps of installing and configuring this 
custom component are shown in the Readme on the main Code page. 

If you want more ideas about ways to configure the component, 
have a look at [[Configuration ideas]].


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

For a breakdown of the individual software components, 
along with information about the improvements we are planning, 
see [[Architectural introduction]]

