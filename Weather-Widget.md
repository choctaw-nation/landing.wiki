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

## `class-weather.php` | View

## `class-bootstrap-icons` | View Helper

