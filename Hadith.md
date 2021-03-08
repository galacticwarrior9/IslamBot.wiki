The hadith commands allow you to send ahadith from [sunnah.com](https://sunnah.com) in English and Arabic. 

### Sending hadith in English

```python
-hadith <hadith collection name> <hadith number>
```

Using this command is not necessary because the bot automatically detects sunnah.com links sent in chat, such as [this](https://sunnah.com/muslim:1051), and will send the linked hadith for you.

#### Example

To send [Sahih Muslim, Hadith #1051](https://sunnah.com/muslim:1051), type:

```python
-hadith muslim 1051
```

#### Hadith collection names

| **Hadith Collection** | **Name for Bot** |
|--|--|
| Musnad Ahmad ibn Hanbal | `ahmad` 
| Mishkat al-Masabih | `mishkat` 
| Sahih al-Bukhari | `bukhari` 
| Sahih Muslim | `muslim` 
| Jami' at-Tirmidhi | `tirmidhi` 
| Sunan Abi Dawud | `abudawud` 
| Sunan an-Nasa'i | `nasai` 
| Muwatta Malik | `malik` 
| Riyadh as-Saliheen | `riyadussalihin `
| Al-Adab al-Mufrad | `adab ` 
| Bulugh al-Maram | `bulugh ` 
| 40 Hadith Qudsi | `qudsi ` 
| 40 Hadith Nawawi | `nawawi ` 
| Hisn al-Muslim (Fortress of the Muslim)^ | `hisn ` 

^ This is not a hadith collection *per se*, but has been included for completeness. 
  
### Sending hadith in Arabic

Use `-ahadith` to send ahadith in Arabic. The command is identical to `-hadith`. 

For example, to send [Sahih al-Bukhari, Hadith #6412](https://sunnah.com/bukhari:6412), type: 

```python
-ahadith bukhari 6412
```
