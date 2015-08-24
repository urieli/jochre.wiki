During segmentation, the page is broken up into columns, paragraphs, rows, groups of shapes (corresponding to words) and shapes (corresponding to letters).

[[images/segmentation.png]]

On the shape level, the following two cases occur frequently:
* split letters: a letter is split into one or more shapes (typically due to unwanted white space breaking the letter up horizontally).
* merged letters: a single shape contains several letters (typically due to unwanted ink joining two letters together).

Evaluation shows that words containing split and merged letters have much lower analysis accuracy than other words. For merged letters, this is because of data sparsity: a given merged letter combination is typically very rare, and is thus much harder to learn than a single letter shape. The total number of possible merged letter combinations is very high: approximately n² where n is the size of the alphabet, for cases where 2 letters are merged. For split letters, although they are also relatively rare, the number of split letter possibilities is more or less equal 2n (the left and right half of each letter). Still, the amount of graphical data available to recognise a split letters is vastly reduced.

Efforts are underway to automatically learn how to unsplit or unmerge letters, so far with mitigated success.