# Analysing an image or PDF file with Jochre

Once you have a model (see [[Training|Training]]), you can analyse any image file or PDF file (containing one image per page).

The command is as follows:
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=analyseFile lang=yi outputDir=data/output letterModel=data/models/letters_yi_maxent.zip beamWidth=10 file=data/input/test.jpeg lexicon=data/lexicon/my_lexicon.zip outputFormat=Text,Alto3,HTML,UnknownWords junkThreshold=0.0 showSeg=false logConfigFile=examples/conf/log4j.properties
</pre>

Parameters:
* letterModel: the model constructed during training
* beamWidth: the number of guesses to make per word - only one guess will appear in the final output, but a higher beamWidth generally provides better analysis (also slower)
* outputFormat: the formats in which output, comma-delimited
* junkThreshold: if above 0, (e.g. 0.3), Jochre will exclude any analyses where it is very unsure of the result (this can happen for bad segmentation, or where it encounters a passage in another alphabet).
* showSeg: whether or not to output an image showing how Jochre segmented the page.
* lexicon: optional. A lexicon containing possible words in your language. See [[Evaluation|Evaluation]].

The available output format:
* Text: plain text (in UTF-8)
* Alto3: the Alto 3 standard format (see http://www.loc.gov/standards/alto/ )
* HTML: prettier than plain text if you open it in a browser!
* UnknownWords: a list of all words in the analysis which were not in Jochre's lexicon