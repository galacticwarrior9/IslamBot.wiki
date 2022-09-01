The bot can send the prayer times for a location using the [aladhan API](https://aladhan.com/prayer-times-api).

## Getting the prayer times for a location

```python
/prayertimes get <location> <optional calculation method>
```

This will send the times for the five obligatory prayers in the location for the current date, as well as for juridicial midnight and [imsak](https://imam-us.org/difference-time-imsak-fajr-prayer).

For example, to get the prayer times for Dubai, type:

```python
/prayertimes get Dubai, United Arab Emirates
```

### Calculation Methods

By default, the Umm al-Qura University prayer time calculation method is used. You can change the default calculation method the bot uses using  `/prayertimes set_calculation_method`.

`/prayertimes list_calculation_methods` will return the list of calculation methods.

A technical explanation of these is available [here](http://praytimes.org/wiki/Prayer_Times_Calculation).