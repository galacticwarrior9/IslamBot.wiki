The **`/calendar`** commands allow you to convert between Hijri and Gregorian dates and view the current Hijri date.

## Current Hijri Date

Use `/calendar hijri_date` to view the current Hijri date.

## Hijri -> Gregorian Date

Convert a Hijri date into a Gregorian date using `/calendar convert_to_gregorian`.

```python
/calendar convert_to_gregorian <Hijri day> <Hijri month number> <Hijri year>
```

For example, to convert 20 Muharram 1445:

```python
/calendar convert_to_gregorian 20 1 1445
```

## Gregorian -> Hijri Date

Convert a Gregorian date into a Hijri date using `/calendar convert_to_hijri`.

```python
/calendar convert_to_hijri <Gregorian day> <Gregorian month number> <Gregorian year>
```

For example, to convert 31 December 2022:

```python
/calendar convert_to_gregorian 31 12 2022
```