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

## 3. Update Form Widgets to use new Autocomplete Geocoding options

Still in Structure > Geo type > Address, but this time 'Manage form display':

![Home > Administration > Structure > Geo type entities > Edit Address > Manage form display | Inline tab ](images/upgrade-1.1.0-geo-address-manage-form-display.png)

There should be 'Default' and 'Inline' displays. You probably want to change both. 'Inline' is the form display used, by default, for the **Directory Entry** location.

### Location field

Clicking on the settings 'cog' on the location. This should be in the 'Geofield Map' mode, although any widget with 'lon' and 'lat' fields should work. The cog is on right:

![Geofield Map widget options](images/upgrade-1.1.0-geo-address-manage-form-display-location-field.png)

* Disable geocoding
* Enable visibility of the Longitude and Latitude fields, if they weren't already.

### Addressfield

Change the widget from 'Address' to 'Address autocomplete', this is a new widget just installed by upgrading the LocalGov Geo module. You probably want to move the address to the top of the form as well.

![Address field moved to the top of the form, and widget being changed to Address autocomplete](images/upgrade-1.1.0-geo-address-manage-form-display-address-widget-type.png)

Click on the settings 'cog' (right) to configure this new widget.

![Addressfield autocomplete settings](images/upgrade-1.1.0-geo-address-manage-form-display-address-widget-settings.png)

Enable the desired **geocoders**. You can have more than one, they are run in order. The default enabled is just Openstreetmap Nominatim - you probably want one that has more data for your area. You also want to configure the widget to populate the **Co-ordinates** to the **location (location) [geofield]** select it in the drop down.

## 4. Update Directory Venue to use the Geo Browser

You can now change any content types with Geo Entity fields to use the Entity Browser supplied with the upgraded LocalGov Geo module. The one content type supplied by default is the from the **LocalGov Directory Venue** module.

The form widget settings for Directory Venue can be found at Structure > Content types > Directory venue selecting the Manage form display tab.

![Home > Administration > Structure > Content types > Directory venue | Mange form display tab | Highlighting the Location field](images/upgrade-1.1.0-geo-venue-manage-fields.png)

By LocalGov Drupal Directories module defaults this used 'Inline entity form - Simple' widget which is great for creating new entities, of just one type, each time. Switching to the Entity Browser will allow selecting existing addresses, so not duplicating them (and information like accessibility), it will also allow adding 'Area' types as well as 'Addresses'.

Switch to 'Entity Browser' widget.

![Drop down selecting the Entity Browser for the widget for Location field](images/upgrade-1.1.0-geo-venue-manage-fields-choose-entity-browser.png)

Select the cog (right) to change the settings and save:

![Entity Browser settings open for Location field](images/upgrade-1.1.0-geo-venue-manage-fields-entity-browser-settings.png)

Changes from the defaults you will want in **Entity browser** to select **Geo Browser** and probably (it works better on the form) change to **Show widget details as open by default**.

## Done

When you go to create a new venue, or edit an existing one, you should new Entity Browser field, and configured address search.