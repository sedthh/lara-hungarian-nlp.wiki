**Lara** also comes with a few stemming algorithms for removing common morphological and inflexional endings from words in Hungarian. Its main use is as part of a term normalization process that is usually done when setting up Information Retrieval systems without relying on dictionaries. The functions work by taking vowel harmonies into account, which could hint whether an ending is an affix or just a part of the actual word and should not be removed. 

# TippMix stemmer
It's called **tippmix** because its results are slightly better than random guessing. You can call the **stemmer.tippmix(text)** function the following way:

```python
from lara import stemmer

text = '''A szövegbányászat a strukturálatlan vagy kis mértékben strukturált szöveges állományokból történő ismeret kinyerésének tudománya; olyan különböző dokumentumforrásokból származó szöveges ismeretek és információk gépi intelligenciával történő kigyűjtése és reprezentációja, amely a feldolgozás előtt rejtve és feltáratlanul maradt az elemző előtt. '''
print(stemmer.tippmix(text))

>>> ['a', 'szövegbányász', 'a', 'strukturál', 'vagy', 'kis', 'mér', 'strukturál', 'szöveg', 'állományok', 'törte', 'ismer', 'kinyerése', 'tudomány', 'oly', 'különböz', 'dokumentumforrások', 'származ', 'szöveg', 'ismere', 'és', 'információ', 'gép', 'intelligencia', 'törte', 'kigyűjtés', 'és', 'reprezentáció', 'amely', 'a', 'fel', 'dolgoz', 'elő', 'rej', 'és', 'fel', 'tár', 'mar', 'az', 'elemz', 'elő']
```

Note that number of returned stems might be larger than the actual number of words in the text, as the stemmer also separates certain adverb particles. 

# Just asking
The **just_asking** stemmer can be used to find the stemmed forms of words in interrogative sentences, so you can use them for search queries. You can call **stemmer.just_asking(text)** function the following way:

```python
from lara import stemmer

print(stemmer.just_asking('Mikor írták az Egri Csillagokat?'))
print(stemmer.just_asking('Milyen hangot adnak ki a kutyák?'))

>>> ['mikor', 'írt', 'az', 'egri', 'csillagok']
>>> ['milyen', 'hang', 'ad', 'ki', 'a', 'kuty']
```
