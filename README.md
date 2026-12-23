[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/integration)
[![Acv at the Marketplace](https://img.shields.io/badge/dynamic/json?url=https://analytics.home-assistant.io/custom_integrations.json&query=$.acv.total&style=for-the-badge&label=Marketplace%20installs)](https://GitHub.com/Cadsters/acv-hass-component/)
[![GitHub issues](https://img.shields.io/github/issues/Cadsters/acv-hass-component.svg)](https://GitHub.com/Cadsters/acv-hass-component/issues/)
# Home Assistant acv-groep component
Integration for bin/waste collection  by acv-groep.

This works in Ede, Renkum, Renswoude, Scherpenzeel, Utrechtse Heuvelrug, Veenendaal, Wageningen, Wijk bij Duurstede.

Add the following to your sensor yaml and change the postcode and house number to whats applicable to yours.
 ```yaml
 - platform: acv
   postcode: 6861GG
   housenumber: 4
   resources:
     - today
     - tomorrow
     - grey
     - green
     - paper
     - packages
     - textile
 ```
###### Original Author: @floriskruisselbrink (Floris Kruisselbrink)
###### Modification for acv-groep by: Cadster
###### Modification for new api address by: aritmeester
