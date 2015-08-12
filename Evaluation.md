# Evaluating an OCR model

In order to evaluate an OCR model, you first need to train the model as described in [[Training|Training]].

This tutorial assumes you have already followed the instructions in Training, so that you have a local PostGreSQL database containing the training corpus built using JochreWeb, as well as an OCR model.

It also assumes that you have marked certain pages in your corpus as "Training - Test".

You can now run the following command:
<pre>
java -Xmx8G -jar jochre-1.1.1b.jar command=evaluate lang=de outputDir=data/eval suffix=_noLex letterModel=letterModel=data/models/letters_yi_maxent.zip imageStatus=test beamWidth=10 save=false userId=1 dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>

Parameters:

* beamWidth: how many guesses to make per word