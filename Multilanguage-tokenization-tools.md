# Tools for various languages #
This page collects tools to be verified and used to support multiple languages for *corpkit*.

## Tokenisation tools ##

Both NLTK and CoreNLP should work well with any European language for tokenisation, though that should be verified separately.


## Stemming ##



NLTK claims Snowball-like tokeniser for multiple languages. 

## Morphological parsers ##
That kind of tools is less available as it requires more work from developers. Here is a list of tools that we can trust, at least a little bit.

| Language | Type | Tool | Status |
|----|----|-----|-----|
| English | Stanford CoreNLP | Stanford CoreNLP | Implemented |
| Estonian | NLTK-compatible | [estNLTK](http://tpetmanson.github.io/estnltk/index.html) | Not started |
| Russian | Custom | [pyMorphy](https://github.com/kmike/pymorphy2) | Not started |
