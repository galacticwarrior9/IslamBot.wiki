## /quran

The `/quran` command sends verses from the Qur'an using an optional [translation](https://github.com/galacticwarrior9/IslamBot/wiki/Qur%27an-Translation-List). If no translation is specified, the verses will be sent in English.


```python
/quran <surah name or number> <verse number> <optional translation> 
```

For example, to send the second verse of Surah al-Fatihah (i.e. the first surah) using Dr Mustafa Khattab's translation:

```python
/quran 1 2 khattab
```

To send multiple verses, we just need to specify the last verse to send. Suppose we now wanted to send verses 2 to 7:

```python
/quran 1 2 7 khattab
```



## /aquran

`/aquran` is identical to `/quran`, but sends the verses in Arabic and therefore does not use a translation parameter.

Suppose we wanted to send verses 5-7 of Surah al-Fatihah (i.e. the first surah) in Arabic. We would use the following command: 

```python
/aquran 1 5 7
```

## Random Verses (/rquran and /raquran)

`/rquran <optional translation>` and `/raquran` send a random translated and Arabic verse, respectively. 

For example, to send a random verse in Turkish:
```python
/rquran turkish
```

## /surah

`/surah` sends basic information about a surah: its number of verses, revelation location and the order in which it was revealed. 

```python
/surah <surah name or number>
```


## /morphology

`/morphology` sends information about the morphology of a word in the Qur'an, and its syntax if the data is available.

```python
/morphology <surah name or number> <verse> <order of word within verse>
```

![Morphology](https://i.gyazo.com/f5512c5554884894b406ee6e202ae49a.png)
