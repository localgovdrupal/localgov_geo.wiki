Version 1.1.0 introduces the [Geo Browser and Address Autocomplete Geocoding]. 
If you have installed before then you can manually change your site to use the new field widgets.

## 1. Update module and database

After upgrading the module - eg: `composer upgrade localgovdrupal/localgov_geo` - run the database updates as you would do normally - eg: `drush updatedb`. 
These updates include adding labels to existing entities and importing the configuration for the Geo Browser.

## 2. Stop populating the address field from the point on the map

Many earlier versions of the module by default hid the address and populated it based on where the point was on the map. This was frequently inaccurate, particularly if using a geocoder with limited address data.

![Home > Administration > Structure > Geo type entities > Edit Address](images/upgrade-1.1.0-geo-address-manage-fields.png)

