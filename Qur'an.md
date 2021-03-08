The `-quran` command allows you to send passages from the Qur'an. 

You can optionally specify the translation to use. [Click here for a list of translations.](https://github.com/galacticwarrior9/IslamBot/wiki/Qur%27an-Translation-List)

### Sending a single verse

```python
-quran <surah number>:<verse number> <optional translation> 
```

For example, to send the second verse of the first chapter of the Qur'an (Surah al-Fatiha) using the translation of Mustafa Khattab, type:

```python
-quran 1:2 khattab
```

### Sending multiple verses
```python
-quran <surah number>:<first verse number>-<last verse number> <optional translation>
```

For example, to send verses 255 to 260 of the second chapter of the Qur'an (Surah al-Baqarah), type:

```python
-quran 2:255-260
```


### Sending verses in Arabic

You can use the `-aquran` command to send passages from the Qur'an in Arabic. This command is identical to `-quran`, although it obviously does not accept a translation parameter.

For example, to send the entirety of Surah al-Fatiha in Arabic (verses 1-7), type:

```python
-aquran 1:1-7
```
