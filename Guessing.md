In Jochre, letter guessing uses supervised machine learning techniques.

During [[training|training]], we construct a letter model based on the annotated training corpus. We can use various classifiers, such as Maximum Entropy or Linear SVM.

Under the hood, this involves applying a set of [[Features|Features]] to each shape in the training corpus, and automatically calculating which features favour which letters.

The exact same set of features is then applied to the shapes during analysis, and the model is used to construct a probability distribution of letters for each shape.

When analysing a given group of shapes to construct a word, we apply what is known as a *beam search* : we keep the _n_ most likely analyses after each step, in what is known as a beam of width _n_. The final result is _n_ possible analyses for each word.
