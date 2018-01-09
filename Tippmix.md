**Lara** also comes with a stemming algorithm for removing common morphological and inflexional endings from words in Hungarian. Its main use is as part of a term normalisation process that is usually done when setting up Information Retrieval systems without relying on dictionaries. It works by taking vowel harmonies into account, which could hint whether an ending is an affix or just a part of the actual word and should not be removed. It's called **tippmix** because its results are slightly better than random guessing. You can call the **tippmix.stemmer(text)** function the following way:

```python
import lara.tippmix as tippmix
text = '''A szövegbányászat a strukturálatlan vagy kis mértékben strukturált szöveges állományokból történő ismeret kinyerésének tudománya; olyan különböző dokumentumforrásokból származó szöveges ismeretek és információk gépi intelligenciával történő kigyűjtése és reprezentációja, amely a feldolgozás előtt rejtve és feltáratlanul maradt az elemző előtt. '''
print(tippmix.stemmer(text))

>>> ['a', 'szövegbányász', 'a', 'strukturál', 'vagy', 'kis', 'mér', 'strukturál', 'szöveg', 'állományok', 'törte', 'ismer', 'kinyerése', 'tudomány', 'oly', 'különböz', 'dokumentumforrások', 'származ', 'szöveg', 'ismere', 'és', 'információ', 'gép', 'intelligencia', 'törte', 'kigyűjtés', 'és', 'reprezentáció', 'amely', 'a', 'fel', 'dolgoz', 'elő', 'rej', 'és', 'fel', 'tár', 'mar', 'az', 'elemz', 'elő']
```

Note that number of returned stems might be larger than the actual number of words in the text, as the stemmer also separates certain adverb particles. 
