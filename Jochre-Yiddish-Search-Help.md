[[images/jochreLogo300px.png]]

This page explains how to perform search queries on Jochre.

You will need to sign in to [the Yiddish Book Center's OCR search](https://ocr.yiddishbookcenter.org/) first for the links below to function.

By default, if you enter several words, Jochre will search for a text containing ANY one of the words, with texts containing all words generally scored higher.

# Query expansion

Jochre expands all search terms to alternative spellings.

* Example: [a search for הונט](https://ocr.yiddishbookcenter.org/?page=1&query=%D7%94%D7%95%D7%A0%D7%98&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=).

By default, jochre expands all search terms to related terms (e.g. verb conjugations, plurals, diminutives, etc.). If you want to switch of this extension, select the "Strict" (שטרענג) option under advanced search.

* Example: [a strict search for הונט](https://ocr.yiddishbookcenter.org/?page=1&query=%D7%94%D7%95%D7%A0%D7%98&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=)

# Phrase search

If you want words to follow one another in the text, you can do a phrase search, by surrounding the phrase with double quotes.

* Example: [a phrase search for "בילן אױף דער לבנה"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%91%D7%99%D7%9C%D7%9F+%D7%90%D7%B1%D7%A3+%D7%93%D7%A2%D7%A8+%D7%9C%D7%91%D7%A0%D7%94%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=).

You can also insert wild cards within a phrase search, using the asterisk, to allow for any word.

* Example: [a phrase search for "פֿון * װעגן"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%A4%D6%BF%D7%95%D7%9F+*+%D7%B0%D7%A2%D7%92%D7%9F%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=) allowing any word between פֿון and װעגן.

You can insert any number of wildcards in a phrase:

* Example: [a phrase with many wildcards: "אַ * װאָס קײנער * * נישט"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%90%D6%B7+*+%D7%B0%D7%90%D6%B8%D7%A1+%D7%A7%D7%B2%D7%A0%D7%A2%D7%A8+*+*+%D7%A0%D7%99%D7%A9%D7%98%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=), requesting one word between אַ and קײנער, and two words between קײנער and נישט. 

# Fuzzy phrase search

A fuzzy phrase search allows a certain number of words between two words, and also an inversing of word order.
It is marked with the tilde.

* Example: [fuzzy search on "בילן לבנה"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%91%D7%99%D7%9C%D7%9F+%D7%9C%D7%91%D7%A0%D7%94%22%7E5&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=), allowing up to 5 words between בילן and לבנה.

# Required terms

Any term or phrase can be marked as required, by placing a + in front of it.

* Example: [search requiring both הונט and "בילן אױף דער לבנה"](https://ocr.yiddishbookcenter.org/?page=1&query=%2B%D7%94%D7%95%D7%A0%D7%98+%2B%22%D7%91%D7%99%D7%9C%D7%9F+%D7%90%D7%B1%D7%A3+%D7%93%D7%A2%D7%A8+%D7%9C%D7%91%D7%A0%D7%94%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=).

# Excluding terms

You can exclude a term or phrase by placing a - in front of it.

* Example: [search requiring "בילן אױף דער" but excluding לבנה](https://ocr.yiddishbookcenter.org/?page=1&query=-%D7%9C%D7%91%D7%A0%D7%94+%22%D7%91%D7%99%D7%9C%D7%9F+%D7%90%D7%B1%D7%A3+%D7%93%D7%A2%D7%A8%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=)

# Wildcards in words

You can place a * or a ? inside a word (but NOT inside a phrase) to allow for 1 wildcard letter (?) or any number of wildcard letters (*).

* Example: [search for a word starting with אױסח and ending with ן](https://ocr.yiddishbookcenter.org/?page=1&query=%D7%90%D7%B1%D7%A1%D7%97*%D7%9F&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=)

# Limiting by author

You can limit your search to certain authors only.

* Example: [Search for "כלב שבכלבים"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%9B%D7%9C%D7%91+%D7%A9%D7%91%D7%9B%D7%9C%D7%91%D7%99%D7%9D%22&author=&author=%7C%7C%D7%93%D7%A2%D7%A8+%D7%98%D7%95%D7%A0%D7%A7%D7%A2%D7%9C%D7%A2%D7%A8%7C%D7%A9%D7%9C%D7%95%D7%9D+%D7%A2%D7%9C%D7%99%D7%9B%D7%9D&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=) in works by דער טונקעלער and שלום עליכם only.

# Excluding authors

You can also exclude certain authors from the search:

* Example: [Search for "כלב שבכלבים"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%9B%D7%9C%D7%91+%D7%A9%D7%91%D7%9B%D7%9C%D7%91%D7%99%D7%9D%22&author=&author=%7C%7C%D7%93%D7%A2%D7%A8+%D7%98%D7%95%D7%A0%D7%A7%D7%A2%D7%9C%D7%A2%D7%A8%7C%D7%A9%D7%9C%D7%95%D7%9D+%D7%A2%D7%9C%D7%99%D7%9B%D7%9D&authorInclude=false&title=&fromYear=&toYear=&sortBy=score&reference=) in works by authors other than דער טונקעלער and שלום עליכם.

# Limiting by year

You can limit the search by publication year (when it is known):

* Example: [Search for "כלב שבכלבים"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%9B%D7%9C%D7%91+%D7%A9%D7%91%D7%9B%D7%9C%D7%91%D7%99%D7%9D%22&author=&author=%7C&authorInclude=false&title=&fromYear=1900&toYear=1920&sortBy=score&reference=) for works published between 1900 and 1920.

# Limiting by reference

You can limit your search to one or more references (separated by spaces).

* Example: [Search for "כלב שבכלבים"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%9B%D7%9C%D7%91+%D7%A9%D7%91%D7%9B%D7%9C%D7%91%D7%99%D7%9D%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=nybc211941) limited to the work referenced by nybc211941.

# Searching by metadata only

If you don't enter a search query, but do enter metadata criteria, Jochre will return the book references without any snippets.

* Example: [A list of all works by דער טונקעלער](https://ocr.yiddishbookcenter.org/?page=1&query=&author=&author=%7C%D7%93%D7%A2%D7%A8+%D7%98%D7%95%D7%A0%D7%A7%D7%A2%D7%9C%D7%A2%D7%A8&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=).
