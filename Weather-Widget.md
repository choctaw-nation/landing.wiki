The `aside-weather-widget.php` template part is pure PHP, but it makes use of a number of classes to make things easy. It follows a type of MVC framework.

## The Aside's Markup 🏠
> At the top of the file, we require  the `weather-widget` and `boostrap-icons` classes, but this might get refactored in the future to live in the `class-theme-init.php` method `load_required_files`. The point is that the files are loaded in the App and ready to use.

Brief Overview:
1. The "Things to Do" page ID is defined, which is where the fetched API data will be stored and retrieved from, and the classes are built.
2. We get today's Temperature and Weather in the first two rows
3. We get the rest of the 5-day forecast in the third row.

_For the rest of the forecast, since we need to start our loop at `index:1` (as `index:0` is _today_ and consumed already), I opted to use a `for` loop instead of a `foreach` with a condition inside of it that skips the first index._

## `class-api.php` | Model
This class gets the data from the [Open Weather API](https://openweathermap.org/api). It requires that a `WEATHER_API_KEY` be defined in an environment's `wp-config.php` file. API Keys are free (to a point).

## `class-weather-widget.php` | Controller
The controller accepts 1 argument: the page id that metadata needs to be stored to. It handles update-headers and whether or not the app can fetch new data (to keep our API usage rate-limited, weather is updated only hour).

Once it gets the data (either from cache or from api rest response), it sets the data to a day-sorted array of `Weather` objects...or returns an error.

## `class-weather.php` | View
This is the main "view" class that provides the WordPress-like API to `get` data bits or to `echo` data as the partner functions (e.g. `get_the_day` and `the_day`).

## `class-bootstrap-icons` | View Helper
Provides some predefined weather SVGs and a simple API (`get_the_icon` and `the_icon`) to return them based on a passed [weather conditions string](https://openweathermap.org/weather-conditions)
