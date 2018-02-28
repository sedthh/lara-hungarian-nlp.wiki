```python
from lara import parser

koszonto	= " Üdvözöllek! Ezen a wikilapon a Lara használatáról olvashatsz! "

tartalom	= {
	"wiki"	: [{"stem":"wiki", "affix":["pédia","cikk","lap","oldal"], "wordclass":"noun"}],
	"read"	: [{"stem":"olvas", "wordclass":"verb"}]
}
egyezes		= parser.Intents(tartalom).match_set(koszonto)
print(egyezes)

>>> {'read', 'wiki'}
```
#### If you are new to Lara [read this summary first](https://github.com/sedthh/lara-hungarian-nlp/wiki/Getting_started/), before getting started.

Wiki articles marked with 🇭🇺 are in Hungarian language.

## Documentation
- [About the Intents Class](https://github.com/sedthh/lara-hungarian-nlp/wiki/Intents/) 🇭🇺 (lara.parser)
- [About the Extract Class](https://github.com/sedthh/lara-hungarian-nlp/wiki/Extract/) (lara.parser)
- [List of NLP functions](https://github.com/sedthh/lara-hungarian-nlp/wiki/NLP/) (lara.nlp)
- [The Tippmix Stemmer Explained](https://github.com/sedthh/lara-hungarian-nlp/wiki/Tippmix/) (lara.tippmix)
- [List of Common Entities](https://github.com/sedthh/lara-hungarian-nlp/wiki/Entities/) (lara.entities)
- [Advanced Caching](https://github.com/sedthh/lara-hungarian-nlp/wiki/Caching/) (lara.parser)

## Examples
- [Intents Class Examples](https://github.com/sedthh/lara-hungarian-nlp/wiki/Intents_examples/) 🇭🇺
- [Extract Class Examples](https://github.com/sedthh/lara-hungarian-nlp/wiki/Extract_examples/)
- [Chatbot Examples](https://github.com/sedthh/lara-hungarian-nlp/wiki/Chatbot_examples/)


## Participating in development
Feel free to use Lara in your Hungarian Chatbot solutions. You can always initialize a pull request or submit a new [issue](https://github.com/sedthh/lara-hungarian-nlp/issues/new) to let us know about a bug. For functions yet to be implemented, see the [to do list](https://github.com/sedthh/lara-hungarian-nlp/wiki/To_do/) .

If you use **Lara** in one of your Chatbot projects, [let us know](https://github.com/sedthh/lara-hungarian-nlp/wiki/Projects)!
