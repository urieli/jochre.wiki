Training involves the automatic construction of an OCR letter guessing model based on a previously annotated training corpus.

To this end, a set of [[Features|Features]] is applied to each shape in the training corpus. These generate a formal description of the shape, which is also associated with a letter, since the corpus has already been annotated.
The probabilistic classifier then applies a machine learning algorithm to iteratively find a relative weight for each possible feature result and each possible letter.
The final set of weights is stored in the OCR model.

In order to train a new OCR model, you need to download and unzip the latest Jochre release.

You also need the following:

* Java v1.7+
* PostGreSQL server v9+ ([download here](http://www.postgresql.org/download/))
* A backup of a training corpus database constructed using JochreWeb

First, you need to restore your backup to your local PostGreSQL database server.

If the backup was created with the following command:
<pre>
pg_dump -Fc -U nlp -W --no-owner --no-privileges jochreyid > jochreyid_yyyymmdd.dump
</pre>

The restore can then be performed as follows:

Create the new user (if it does not yet exist);
<pre>
sudo -u postgres createuser -P nlp
Enter password for new role:
Enter it again:
Shall the new role be a superuser? (y/n) y
</pre>

Create the new database (you can choose any name you like, "jochreyid" below is for jochre and Yiddish):
<pre>
sudo -u postgres createdb -O nlp -E "UTF8" jochreyid
</pre>

Restore the database dump:
<pre>
pg_restore -U nlp -W -d jochreyid jochreyid_yyyymmdd.dump
</pre>

You will need to correct the file in examples/conf/jdbc.properties to point at your new database with the new login credentials.

It is assumed that certain pages were marked as "Training - Validated" in JochreWeb, and other pages as "Training - Test".

We can now run training as follows (MaxEnt model):
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=train lang=yi features=examples/features/letters_simple.txt letterModel=data/models/letters_yi_maxent.zip algorithm=MaxEnt iterations=100 cutoff=3 imageStatus=training dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>

Parameters:
* lang: the 2-letter ISO code for your language. If your language has no 2-letter code, use another language that's close to yours.
* features: a file containing feature descriptors to use in training, as described in [[Features|Features]].
* letterModel: the location of the OCR model to save. Note that you can choose to name the model anything you like.
* imageStatus: which images to use for training. If you choose "training", it will include all images marked "Training - validated" on JochreWeb. If you choose "all", it will include all images marked "Training - Validated", "Training - Heldout", and "Training - Test". Other options are "test" and "heldOut". You can include several comma-delimited options.
* algorithm: MaxEnt or LinearSVM
* iterations: number of training iterations for MaxEnt. More is better. Try 100 to start with.
* cutoff: how many times a feature must appear to be included in training. Default is 1.

A similar command for a linear SVM model (more accurate, but longer to train):
<pre>
java -Xmx2G -jar jochre-1.1.2b.jar command=train lang=yi features=examples/features/letters_simple.txt letterModel=data/models/letters_yi_svm.zip algorithm=LinearSVM linearSVMCost=0.5 linearSVMEpsilon=0.1 cutoff=3 imageStatus=training dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>

Parameters for LinearSVM:
* algorithm: LinearSVM
* linearSVMCost: the linear SVM C parameter. Values to try are powers of 2: 0.125, 0.25, 0.5, 1.0, 2.0, 4.0
* linearSVMEpsilon: the linear SVM epsilon parameter. Values to try are: 0.01, 0.02, 0.05, 0.1, 0.2, 0.5, 1.0

### Changing page status
If for any reason your database copy has the wrong statuses, you can update them locally as follows.
Run psql for your database (or open the SQL editor in pgAdminIII).

Run the following queries to update all pages in a given document (the document id can be seen on JochreWeb):
<pre>
UPDATE ocr_image SET image_imgstatus_id=(SELECT imgstatus_id FROM ocr_image_status WHERE imgstatus_name='Training - validated')
WHERE image_page_id IN (SELECT page_id FROM ocr_page WHERE page_doc_id=8);
</pre>

Run the following query to update a page by index:
<pre>
UPDATE ocr_image SET image_imgstatus_id=(SELECT imgstatus_id FROM ocr_image_status WHERE imgstatus_name='Training - validated')
WHERE image_page_id IN (SELECT page_id FROM ocr_page WHERE page_doc_id=8 AND page_index=15);
</pre>

The image statuses that can be used are:
* 'Training - new' : exclude from training and evaluation
* 'Training - validated' : use for training
* 'Training - hold-out' : use for evaluation during model tuning
* 'Training - test' : use for final evaluation
