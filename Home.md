[[images/jochreLogo300px.png]]

Jochre is a supervised machine learning based OCR engine.

There are several phases :

1. **[[Annotation|Annotation]]** - Annotation of a training/evaluation corpus using JochreWeb
1. **[[Training|Training]]** - Construction of the OCR model
2. **[[Evaluation|Evaluation]]** - Evaluating the accuracy of the OCR model
3. **[[Analysis|Analysis]]** - Use of an existing model to analyse new scanned pages

Annotation requires the JochreWeb application.
Training and evaluation require a Jochre database constructed using JochreWeb.
Analysis requires a model constructed during training, but no longer requires the database used to construct the model.

During analysis (and evaluation), Jochre involves the following steps:

1. **[[Segmentation|Segmentation]]** : break up the images into paragraphs, rows, groups (representing words) and shapes (representing letters). This uses ad-hoc statistical algorithms.
2. **[[Guessing|Guessing]]** : apply the model to guess the _n_ most probable words for each group (this list is known as the "beam").
3. **[[Post-processing|Post-processing]]** : use of a lexicon to reorder the words in the beam, and select the most likely analysis.


