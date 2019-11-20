[[images/jochreLogo300px.png]]

This page explains how to perform search queries on Jochre.

You will need to sign in to [the Yiddish Book Center's OCR search](https://ocr.yiddishbookcenter.org/) first for the links below to function.

By default, if you enter several words, Jochre will search for a text containing ANY one of the words, with texts containing all words generally scored higher.

# Query extension

Jochre extends all search terms to alternative spellings.

* Example: [a search for הונט](https://ocr.yiddishbookcenter.org/?page=1&query=%D7%94%D7%95%D7%A0%D7%98&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=).

By default, jochre extends all search terms to related terms (e.g. verb conjugations, plurals, diminutives, etc.). If you want to switch of this extension, select the "Strict" (שטרענג) option under advanced search.

* Example: [a strict search for הונט](https://ocr.yiddishbookcenter.org/?page=1&query=%D7%94%D7%95%D7%A0%D7%98&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=)

# Phrase search

If you want words to follow one another in the text, you can do a phrase search, by surrounding the phrase with double quotes.

* Example: [a phrase search for "בילן אױף דער לבנה"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%91%D7%99%D7%9C%D7%9F+%D7%90%D7%B1%D7%A3+%D7%93%D7%A2%D7%A8+%D7%9C%D7%91%D7%A0%D7%94%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=).

You can also insert wild cards within a phrase search, using the asterisk, to allow for any word.

* Example: [a phrase search for "פֿון * װעגן"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%A4%D6%BF%D7%95%D7%9F+*+%D7%B0%D7%A2%D7%92%D7%9F%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&strict=true&sortBy=score&reference=) allowing any word between פֿון and װעגן.

You can insert any number of wildcards in a phrase:
* Example: [a phrase with many wildcards: "אַ * װאָס קײנער * * נישט"](https://ocr.yiddishbookcenter.org/?page=1&query=%22%D7%90%D6%B7+*+%D7%B0%D7%90%D6%B8%D7%A1+%D7%A7%D7%B2%D7%A0%D7%A2%D7%A8+*+*+%D7%A0%D7%99%D7%A9%D7%98%22&author=&author=%7C&authorInclude=true&title=&fromYear=&toYear=&sortBy=score&reference=), requesting one word between אַ and קײנער, and two words between קײנער and נישט. 