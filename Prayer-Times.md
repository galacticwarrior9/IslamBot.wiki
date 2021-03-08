The bot can send the prayer times for a location using the [aladhan API](https://aladhan.com/prayer-times-api).

## Getting the prayer times for a location

```python
-prayertimes <location>
```

This will send the times for the five obligatory prayers in the location for the current date, along with the times for juridical midnight and [imsak](https://imam-us.org/difference-time-imsak-fajr-prayer).

For example, to get the prayer times for Dubai, type:

```python
-prayertimes Dubai, United Arab Emirates
```

### Calculation Methods

By default, the Umm al-Qura University prayer time calculation method is used. If you would like to use a different one, type `-setcalculationmethod`.

A technical explanation of these is available [here](http://praytimes.org/wiki/Prayer_Times_Calculation).

## Prayer time reminders

You can set up prayer time reminders using `-addprayerreminder`. Reminders can be sent in both DMs and servers.

*Note: this feature does not always work at the moment. Do not rely on it for timing your prayers.*

If you created a prayer time reminder in DMs but no longer want to receive it, use `-removepersonalprayerreminder`. If you created one in a channel and no longer want to receive it, type `-removeprayerreminder`.