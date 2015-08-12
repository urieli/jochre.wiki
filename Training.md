# Training a new OCR model

In order to train a new OCR model, you need to download and unzip the latest Jochre release.

You also need the following:

* Java v1.7+
* PostGreSQL server v9+
* A backup of a training corpus database constructed using JochreWeb

First, you need to restore your backup to your local PostGreSQL database server.

If the backup was created with the following command:
<pre>
pg_dump -Fc -U jochre -W --no-owner --no-privileges jochreyid > jochreyid_yyyymmdd.dump
</pre>

The restore can then be performed as follows:

Create the new user (if it does not yet exist);
<pre>
sudo -u postgres createuser -P jochre
Enter password for new role:
Enter it again:
Shall the new role be a superuser? (y/n) y
</pre>

Create the new database (you can choose any name you like, "jochreyid" below is for jochre and Yiddish):
<pre>
sudo -u postgres createdb -O jochre -E "UTF8" jochreyid
</pre>

Restore the database dump:
<pre>
pg_restore -U jochre -W -d jochreyid jochreyid_yyyymmdd.dump
</pre>

You will need to correct the file in examples/conf/jdbc.properties to point at your new database with the new login credentials.

It is assumed that certain pages were marked as "Training - Validated" in JochreWeb, and other pages as "Training - Test".

We can now run training as follows (MaxEnt model):
<pre>
java -Xmx8G -jar jochre-1.1.1b.jar command=train lang=yi features=examples/features/letters_simple.txt letterModel=data/models/letters_yi_maxent.zip algorithm=MaxEnt iterations=100 cutoff=3 imageStatus=training dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>

Note that you can choose to name the model anything you like.
For the language, choose an approximate ISO two-letter code of your target language (e.g. "de" for Alsacian).

A similar command for a linear SVM model (more accurate, but longer to train):
<pre>
java -Xmx8G -jar jochre-1.1.1b.jar command=train lang=yi features=examples/features/letters_simple.txt letterModel=data/models/letters_yi_svm.zip algorithm=LinearSVM linearSVMCost=0.5 linearSVMEpsilon=0.1 cutoff=3 imageStatus=training dataSource=examples/conf/jdbc.properties logConfigFile=examples/conf/log4j.properties
</pre>