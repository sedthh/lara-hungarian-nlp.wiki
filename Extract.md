The `lara.parser.Extract()` class lets you easily process short texts for further analysis. You can find further examples [here](https://github.com/sedthh/lara-hungarian-nlp/wiki/Extract_examples/).

```python
from lara import parser

text	= 'feldolgozandó szöveg'
example	= parser.Extract(text)
```

| Function | Description |
| ---         | ---     |
| `example.hashtags()` | Returns a list of extracted #hashtags. |
| `example.mentions()` | Returns a list of extracted @mentions. |
| `example.urls()` | Returns a list of extracted valid URLs. |
| `example.smileys()` | Returns a list of extracted common smileys (does not return emojis). |
| `example.dates()` | Returns matches for different valid Hungarian date formats like: 2017.12.31, 17/12/31-én, december 31. |
| `example.currencies()` | Returns matches for common money formats like: $5.000, 5 000 dollár, 5000.- |
| `example.commands()` | If a message starts with the \\ character, it will return the following command and the array of arguments as a tuple. If no arguments are given, the array of arguments will be empty in the tuple. If no command was found (string does not start with \\) it will return a tuple with an empty string and an empty array `('',[])` . Useful for detecting commands sent to a Chatbot. |
| `example.emojis()` | Returns list of extracted emojis. 👌 |
| `example.tokenizer()` | Returns words in text as a list. Note that this function only uses regular expressions. |
| `example.number_of_words()` | Returns number of words in text, based on the words received from the tokenizer function. |
| `example.hasDigits()` | `True` if text contains any digits, `False` otherwise. |