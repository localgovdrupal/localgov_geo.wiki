LocalGov Geo uses the [Drupal Geocoder module](https://drupal.org/project/geocoder) which in turn uses the [Geocoder PHP Library](https://geocoder-php.org/). This supports a [wide range of geocoder providers](https://geocoder-php.org/docs/#providers) and offers a straightforward way to add more.

By **default** the **address** geocoder is Nominatim using OpenStreetmap data. Its [very reasonable Terms of Service](https://operations.osmfoundation.org/policies/nominatim/) allow us to make limited queries without requiring you to do more configuration, like registering an API key, so it works out-of-the-box for testing. The data is the very flexible [Open Data Commons Open Database Licensed](https://opendatacommons.org/licenses/odbl/). **Why doesn't it find...** In the UK however at the moment OpenStreetMap does lack some information you might expect, like a lot of house numbers for example - contributing to OpenStreetMap helps this. Nominatim as a free service does also only accept a limited number of queries. Because of both these reasons you want to configure another geocoder for use on your production site.

## Adding Geocoders

Geocoders such as ArcGIS, Google, Mapbox, Here, OpenCage etc. can be added with just some additional configuration. The process is much the same for each of them, some configuration might be different. You will usually need an account with the service, API key, and agree to keep their terms and conditions.

### Example: ArcGIS