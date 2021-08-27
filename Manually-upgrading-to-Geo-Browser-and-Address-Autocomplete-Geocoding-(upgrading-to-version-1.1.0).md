Version 1.1.0 introduces the [Geo Browser and Address Autocomplete Geocoding]. 
If you have installed before then you can manually change your site to use the new field widgets.

## 1. Update module and database

After upgrading the module - eg: `composer upgrade localgovdrupal/localgov_geo` - run the database updates as you would do normally - eg: `drush updatedb`. 
These updates include adding labels to existing entities and importing the configuration for the Geo Browser.

## 2. Stop populating the address field from the point on the map

Many earlier versions of the module by default hid the address and populated it based on where the point was on the map. This was frequently inaccurate, particularly if using a geocoder with limited address data.

Go to update the fields of the Geo Type (Administration > Structure > Geo Type > Address)

![Home > Administration > Structure > Geo type entities > Edit Address](images/upgrade-1.1.0-geo-address-manage-fields.png)

Here edit the **Address** (postal_address) field; and set the Geocoding to none:

![Edit address field configuration](images/upgrade-1.1.0-geo-address-manage-fields-addressfield.png)

**If this option is not visible:** it might still be active. The setting isn't removed on uninstallation of the module, and **Geocoder** module still operates on the setting! To check, and disable it, you have to (re-)enable the **Geocoder Address** (geocoder_address) module. The setting will then be visible.

This setting can also be seen, and removed, in the configuration `field.field.localgov_geo.address.postal_address.yml` third party settings if preferred.

You can now uninstall the **Geocoder Address** (geocoder_address) module if it's no longer used elsewhere.
