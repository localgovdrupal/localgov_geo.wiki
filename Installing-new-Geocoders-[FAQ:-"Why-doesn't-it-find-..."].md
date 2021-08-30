LocalGov Geo uses the [Drupal Geocoder module](https://drupal.org/project/geocoder) which in turn uses the [Geocoder PHP Library](https://geocoder-php.org/). This supports a [wide range of geocoder providers](https://geocoder-php.org/docs/#providers) and offers a straightforward way to add more.

By **default** the **address** geocoder is Nominatim using OpenStreetmap data. Its [very reasonable Terms of Service](https://operations.osmfoundation.org/policies/nominatim/) allow us to make limited queries without requiring you to do more configuration, like registering an API key, so it works out-of-the-box for testing. The data is the very flexible [Open Data Commons Open Database Licensed](https://opendatacommons.org/licenses/odbl/). **Why doesn't it find...** In the UK however at the moment OpenStreetMap does lack some information you might expect, like a lot of house numbers for example - contributing to OpenStreetMap helps this. Nominatim as a free service does also only accept a limited number of queries. Because of both these reasons you want to configure another geocoder for use on your production site. GIS departments might well have their preferred systems for your region.

## Adding Geocoders

Geocoders such as ArcGIS, Google, Mapbox, Here, OpenCage etc. can be added with just some additional configuration. The process is much the same for each of them, some configuration might be different. You will usually need: an account with the service; API key/oAuth token/other authentication; and to keep to their terms and conditions.

### Example: ArcGIS Online

#### Set up an App on ArcGIS Online

To be allowed to store Geocode results you will need a paid account with permission to do so. You then create an 'oAuth 2.0' app.

Logging into you ArcGIS account you will see something like:

![ArcGIS Online add auth 2.0 app](images/enabling-geocoder-02-provider-arcgis-oauth.png)

The app has a Client ID, and a Client secret. It also has a temporary token. You don't need this as Drupal Geocoder will generate them when required.

#### Install the ArcGIS Online provider

First add the ArcGIS provider. You can find he [providers list](https://geocoder-php.org/docs/#providers) and [Packagist](https://packagist.org/providers/geocoder-php/provider-implementation) basic installation instructions are also on them. These have related [plugins](https://git.drupalcode.org/project/geocoder/-/tree/8.x-3.x/src/Plugin/Geocoder/Provider) to make them 'automagically' with geocoder.

So for ArcGIS:
`
composer require geocoder-php/arcgis-online-provider
`

#### Configure the ArcGIS Plugin

Visit Home > Administration > Configuration > System > Geocoder configuration > Geocoder providers and add a new gecoder. You should now see your new gecoder in the list. 
[Help: If you don't see your new plugin immediately after clearing caches there's an [autoloader caching bug](https://www.drupal.org/project/geocoder/issues/3153678) - you could try the patch, restart apache, or install another module, they will all make it appear.]

![Select the Arc GIS Online Token plugin](images/enabling-geocoder-01-provider-select-add.png)

The [Arc GIS Online Token plugin (patch)](https://www.drupal.org/project/geocoder/issues/3179963) is the provider that permits you to store geocoder results.

Once you have added the new provider plugin you will get the configuration page

![Input the user name and password you got from ArcGIS](images/enabling-geocoder-03-configure-arcgistoken.png)

Most of the providers have similar configurations. Some just require a single API key, others a public key and a secret one.

#### Configure LocalGov Geo to use your new provider

Configure the form address element to use the new Geocoder. You can have more than one geocoder, and order them if you want.

You will find the configuration for the form element on Home > Administration > Structure > Geo type entities > Edit Address > Manage form display

Here if you don't already have the Address Field using the Address Autocomplete widget see [Enabling Geo Browser and Address Autocomplete Geocoding (upgrading to version 1.1.0)](https://github.com/localgovdrupal/localgov_geo/wiki/Enabling-Geo-Browser-and-Address-Autocomplete-Geocoding-(upgrading-to-version-1.1.0)).

Select the settings cog right and enable the new provider.

![Address field autocomplete widget settings with Arc GIS Online Token enabled](images/enabling-geocoder-04-configure-form.png)