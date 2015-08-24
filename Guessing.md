In Jochre, letter guessing uses supervised machine learning techniques.

During [[training|training]]], we construct a letter model based on the annotated training corpus. We can use various classifiers, such as Maximum Entropy or Linear SVM.

Under the hood, this involves applying a set of features to each shape in the training corpus, and automatically calculating which features favour which letters.

The features are then applied to the shapes during analysis, and the model is used to construct a probability distribution of letters for each shape.

When analysing a given group of shapes to construct a word, we keep the _n_ most likely analyses after each step, in what is known as a beam of width _n_. The final result is _n_ possible analyses for each word.

## Available features

Jochre comes with a set of built-in generic features, including:
* Ngram2 : the letter guessed by Jochre (or annotated) for the previous shape
* Ngram3 : the letters guessed by Jochre (or annotated) for the two previous shapes
* SectionRelativeBrightnessGrid : The shape is first divided into a p×q grid. We then calculate the relative blackness of each section of the grid with respect to the blackness of the darkest section. Typically we divide the shape into 9 vertical and 5 horizontal sections.
* VerticalSize : The vertical size of the shape, divided by the x-height (the height of a lowercase letter such as "x" which doesn't extend below the baseline or above the meanline).
* VerticalElongation : The ratio of the shape's height to its width.
* BaselineDistance : The extension of the shape below the baseline, with respect to the x-height.
* LastShapeInSequence : Is the current shape the last one in the current group?
* TouchesBaseLine : Does this shape touch the baseline?
* TouchesMeanLine : Does this shape touch the meanline?

Specialised features have also been developed for Yiddish, making it easier to recognise "chupchiks" used to differentiate reysh and daled or gimel and nun:
<table>
<tr><td><img src="images/DaledWithCircle.gif" /><td><td><img src="images/reysh.gif" /></td></tr>
</table>
These features are coded in Java, and take a lot of effort. It is unlikely that they will be coded for other languages. A better approach would be to use other machine-language techniques which automatically construct such features from combinations of basic features.


