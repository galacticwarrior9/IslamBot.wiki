The **`/mushaf`** commands allow you to explore the *mushaf*. 

For the commands below, the mushaf will highlight where *tajweed* rules apply if the `<highlight tajweed>` parameter is `True`.

![Example image](https://i.gyazo.com/7939efb971daad1c4997c7b7daded15a.png)

## Viewing a verse on the mushaf

To view a verse on the *mushaf*:

```python
/mushaf by_ayah <surah name or number> <optional verse number> <highlight tajweed>
```

If no verse is specified, the page containing the first verse of the surah will be displayed.


## Viewing a page on the mushaf

To view a specific page on the *mushaf*:

```python
/mushaf by_page <page number> <highlight tajweed>
```

The bot will send the corresponding page in the standard Medinan *mushaf*, which consists of 604 pages. 


## Viewing a random page of the mushaf

Use `/rmushaf <highlight tajweed>` to view a random page on the mushaf. 

