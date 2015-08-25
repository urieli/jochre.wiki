During letter guessing, Jochre constructs a beam of width _n_ containing the _n_ most probable analyses for the word in question.

Currently, post-processing involves reranking the word guesses in the beam, by lowering the scores of unknown words.
These are simply multiplied by a factor, using the command-line option misnamed "smoothing" (since it is NOT applied as additive smoothing).

For example, in an Occitan text, we might encounter the word "acordat" seen below.
If we run Jochre analysis with a beam width of 3, a lexicon containing the word "acordat", and smoothing=0.5, we might get the following analysis:

<table>
<tr><td><img src="images/acordat.gif" width="100px"/></td><td><b>initial score</b></td><td><b>known?</b></td><td><b>adjusted score</b></td></tr>
<tr><td>acordot</td><td>72.0%</td><td>no (×0.5)</td><td>36.0%</td></tr>
<tr><td>acordat</td><td>70.1%</td><td>yes (×1.0)</td><td>70.1%</td></tr>
<tr><td>acordet</td><td>74.3%</td><td>no (×0.5)</td><td>32.2%</td></tr>
</table>

As can be seen, the analysis "acordot" was initially most probable, but after post-processing, "acordat" became the most probable.

The actual unknown word reduction factor to apply depends on lexicon coverage and training corpus quality. For Yiddish and Occitan, our experiments currently show an ideal factor of 0.75.

Given a lexicon with relative word frequencies, it is also possible to increase the score of common words by a logarithmic factor, although in our experiments this does not improve analysis.
