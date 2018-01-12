The `lara.parser.Extract()` class lets you easily process short texts for further analysis. You can find further examples [here](https://github.com/sedthh/lara-hungarian-nlp/wiki/Extract_examples/).

```python
from lara import parser

text	= 'feldolgozandó szöveg'
example	= parser.Extract(text)
```

Some functions will not just find certain strings in the given text, but also normalize them. 

| Function | Description | Normalized output |
| ---         | ---     | ---     |
| `example.hashtags([normalize=True])` | Returns a list of extracted #hashtags. | All hashtags will be converted to lower case if normalized. |
| `example.mentions()` | Returns a list of extracted @mentions. | |
| `example.urls()` | Returns a list of extracted valid URLs. | |
| `example.smileys()` | Returns a list of extracted common smileys (does not return emojis). | |
| `example.digits([n=0, normalize=True])` | Returns digits with n places (or all digits if `n`<=0). Allows spaces, dots, commas and hyphens to be in between the digits. | Normalized output will only return the digits without any special characters between them (for example: '00-00' would return '0000' for `n=4` in this case). |
| `example.numbers([decimals=True])` | Returns list of possible numbers as `float`s if `decimals` is `True`. Returns only valid integers otherwise as `list` of `int`s. | |
| `example.percentages([normalize=True])` | Returns list of possible percentages as strings. | ",7 %" would be "0.7%" if normalized. | 
| `example.phone_numbers([normalize=True])` | Returns list of valid Hungarian phone numbers. | All phone numbers would be converted to +36 XX 1234567 or +36 X 1234567 format if normalized. | 
| `example.dates()` | Returns matches for different valid Hungarian date formats like: 2017.12.31, 17/12/31-én, december 31. | _TODO: normalizer function coming soon_ |
| `example.times([normalize=True,current=-1])` | Returns list of valid times. Hours and minutes must be numbers. Takes current time into account to solve ambiguous declarations. (You can turn this feature off, by setting `current=0` or override the user's datetime by passing your own hour value, like `current=23`) | If normalized, "holnap délután háromnegyed 2 után 2 perccel" would return "13:47" |
| `example.durations()` | Returns matches for time intervals, where a number is followed by a duration: 3 napig, 4.5 perc múlva  | _TODO: normalizer function coming soon_ |
| `example.currencies([normalize=True])` | Returns list of possible common money formats ($5.000, 5 000 dollár, 5000.-) as `string`s. Works with HUF, EUR, USD, GBP and JPY. | "Ez a ruha 19 dollárba és 99 centbe kerül" would match "19 dollárba és 99 centbe" and return "19.99 USD" if normalized. |
| `example.commands()` | **Not to be confused with the commands entity.** If a message starts with the \\ character, it will return the following command and the array of arguments as a tuple. If no arguments are given, the array of arguments will be empty in the tuple. If no command was found (string does not start with \\) it will return a tuple with an empty string and an empty array `('',[])` . Useful for detecting commands sent to a Chatbot. | |
| `example.emojis()` | Returns list of extracted emojis. 👌 | |

Other functions for text processing:

| Function | Description |
| ---         | ---     |
| `example.tokenizer()` | Returns words in text as a list. Note that this function only uses regular expressions. |
| `example.number_of_words()` | Returns number of words in text, based on the words received from the tokenizer function. |
| `example.hasDigits()` | `True` if text contains any digits, `False` otherwise. |