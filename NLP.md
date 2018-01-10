Lara comes with a handful of NLP functions that can be used for information retrieval. 

| Function | Description |
| ---         | ---     |
| `lara.nlp.strip_accents(text)` | Returns text without accents (á->a, é->e, etc.). |
| `lara.nlp.trim(text)` | Trims text *and* also removes all whitespaces. |
| `lara.nlp.remove_line_breaks(text, [replace=''])` | Removes line breaks from text. |
| `lara.nlp.remove_punctuation(text, [replace=''])` | Removes punctuation from text. |
| `lara.nlp.remove_double_letters(text, [replace=''])` | The function replaces characters that are followed by the same character multiple times into single characters (kappan->kapan, busszal->buszal). Case sensitive. |
| `lara.nlp.remove_space_between_numbers(text,[replace=''])` | Removes whitespaces and hyphens between numbers (useful for aprsing phone numbers). |
| `lara.nlp.remove_urls(text,[replace=''])` | Removes valid URLs from text. |
| `lara.nlp.remove_email_addresses(text,[replace=''])` | Removes valid e-mail addresses from text. |
| `lara.nlp.remove_html_tags(text,[replace=''])` | Removes possible HTML tags from text with regular expressions. Regular epressions are not the most efficient solutions for parsing HTML but it usually works for chat messages. |
| `lara.nlp.remove_smileys(text)` | Removes common smileys from text (does not remove emojis). |
| `lara.nlp.vowel_harmony(word,[vegyes=True])` | Returns the vowel harmony for a word. Can return 'magas', 'mely' and 'vegyes' if optional vegyes parameter was set to True. |
| `lara.nlp.is_vowel(letter)` | Returns True if the letter is a vowel. Returns False otherwise. |
| `lara.nlp.is_consonant(letter)` | Returns True if the letter is a consonant. Returns False otherwise. |
| `lara.nlp.vowel_ending(word)` | Returns True if word ends with a vowel. Returns False otherwise. |
| `lara.nlp.consonant_ending(word)` | Returns True if word ends with a consonant. Returns False otherwise. |
| `lara.nlp.number_of_words(text)` | Returns number of words in text, based on the words received from the tokenizer function. |
| `lara.nlp.crop_text(text,limit=100,end='...',reverse=False)` | Returns a maximum of **limit** letters without cutting words in half. If the returned text is longer than the maximum number of letters allowed, the **end** string will be attached to the text. If **reverse** is True, the function will start from the end of the text and add the **end** string to the beggining if needed. |
| `lara.nlp.tokenizer(text)` | Returns words in text as a list. Note that this function only uses regular expressions. |
| `lara.nlp.is_gibberish(text)` | Returns True if text is most likely just gibberish. |
| `lara.nlp.strip_context(text,[context="search\|request\|mail"],[including=None])` | Removes words from text that are unimportant based on ceontext. If **context** is set to "search", words regarding search commands are removed, so the rest of the text could be used as a clean search query. If **context** is set to "request", common words used for making a request are removed from the text, cleaning the query. If **context** is set to "mail", common formalities used in e-mails will be removed from the query. The optional **including** variable can be either a regular expression or a string used as a regular expression. If set, matching words characters will also be removed from the text.** See example below.** |
| `lara.nlp.remove_stopwords(text,negation=True)` | Removes common Hungarian stopwords from text. If **negation** is True, the words ne, nem, se, sem, semmi, hanem will also be removed. |
| `lara.nlp.ngram(tokens,[n=2])` | Returns list of ngrams generated from the list of **tokens** provided. |

An example for the `lara.nlp.strip_context(text,[context="search\|request\|mail"],[including=None])` function:

```python
from lara import parser, entities, nlp

user_text		= 'Keress rá arra, hogy a dolmányos gödlicét mivel kell etetni!'
	
commands		= entities.commands()
commands_match		= parser.Intents(commands).match_set(user_text)

if 'search' in commands_match:
	print('Keressek rá erre?') 
	keywords		= nlp.strip_context(user_text,"search")
	print('"',keywords,'"')

>>> Keressek rá erre?
>>> " dolmányos gödlicét etetni "
```

Further NLP functions to retrieve the rhythmic structure of Hungarian verse lines, because why not:

| Function | Description |
| ---         | ---     |
| `lara.nlp.metre(text)` | Returns the rhythmic structure of a *verse line* as list of 'u' and '-' characters (former meaning short, latter meaning long foot). For instance: metre('Bús düledékeiden, Husztnak romvára megállék;') would return ['-', 'u', 'u', '-', 'u', 'u', '-', '-', '-', '-', '-', 'u', 'u', '-', '-'] |
| `lara.nlp.metre_pattern(match,pattern)` | Returns True if the the list representing the rhythmic structure of a *verse line* matches the given pattern, defined as a list of 'u' and '-' characters. |
| `lara.nlp.is_hexameter(pattern)` | Returns True if the the metre list representing the rhythmic structure of a *verse line* is a valid Hexameter. |
| `lara.nlp.is_pentameter(pattern)` | Returns True if the the metre list representing the rhythmic structure of a *verse line* is a valid Pentameter. For example:  is_pentameter(metre('Csend vala, felleg alól szállt fel az éjjeli hold.')) would return True |
| `lara.nlp.number_of_syllables(word, [rhyme=False])` | Returns the number of syllables in a word based on the number of its vowels. If **rhyme** is se to True, the returned number of syllables will be harshly based on pronunciation instead (by taking acronyms in account). |
