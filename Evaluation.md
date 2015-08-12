# Evaluating an OCR model

In order to evaluate an OCR model, you first need to train the model as described in [[Training|Training]].

This tutorial assumes you have already followed the instructions in Training, so that you have a local PostGreSQL database containing the training corpus built using JochreWeb, as well as an OCR model.

It also assumes that you have marked certain pages in your corpus as "Training - Test".

You can now run the following command:
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=evaluate lang=yi outputDir=data/eval suffix=_noLex letterModel=letterModel=data/models/letters_yi_maxent.zip imageStatus=test beamWidth=10 save=false userId=1 dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>

Parameters:

* beamWidth: how many guesses to make per word

## Evaluating with a lexicon

During post-processing, Jochre can correct its analyses by means of lexicon.
The lexicon simply needs to list one word per line, giving possible words in the target language.
The lexicon loads faster if it is serialized.
To serialize a lexicon, run the following command:
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=serializeLexicon lang=de file=data/lexicon/my_lexicon.txt outputFile=data/lexiconZip/my_lexicon.zip
</pre>

You can now evaluate with the lexicon as follows:
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=evaluate lang=yi outputDir=data/eval suffix=_lex letterModel=letterModel=data/models/letters_yi_maxent.zip imageStatus=test beamWidth=10 save=false userId=1 dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties lexicon=data/lexiconZip/my_lexicon.zip smoothing=0.75
</pre>

Parameters:
* lexicon: the serialized lexicon, or a directory containing one or more serialized lexicons
* smoothing: the factor by which the probability unknown words will be multiplied. Each word in the beam is given a probability. If a word is known in the lexicon, it retains its original probability. If a word is unknown, the probability will be multiplied by this factor.

## Evaluation output files
