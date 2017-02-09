Annotation uses the Jochre Web application to upload the image files constituting the training/evaluation corpus, and annotate the correct letters corresponding to each word in the corpus.

[[images/annotation.png]]

# Installation

## Prerequisites

- Java v1.8+
- Tomcat v8+ (or equivalent servlet application server)
- Postgresql server and client v9+
- Git client
- Maven v3.3+

## Getting the source code and building

Place yourself where you like and clone the repository:

<pre>
git clone git@github.com:urieli/jochre.git
cd jochre
cd jochre_parent
mvn clean
mvn package
</pre>

Create the database on postgresql, and populate it with the following scripts:
- https://github.com/urieli/jochre/blob/master/jochre_core/sql/jochre_schema.sql
- https://github.com/urieli/jochre/blob/master/jochre_core/sql/insert_img_status.sql
- https://github.com/urieli/jochre/blob/master/jochre_core/sql/insert_param.sql
- https://github.com/urieli/jochre/blob/master/jochre_core/sql/insert_user.sql

Copy the configuration in my_path/jochre/jochre_web/examples/jochre-web-occitan.conf
and change the parameters to point at your database and your locale.

Edit the Tomcat config file to point at your configuration:
<pre>
sudo vim /etc/systemd/system/tomcat.service
</pre>

And add the following line:
<pre>
Environment='CATALINA_OPTS=-Xms512M -Xmx4G -server -XX:+UseParallelGC -Dconfig.file=/my_path/jochre/jochre_web/examples/jochre-web-occitan.conf'
</pre>

Create the log directory and change permissions:
<pre>
sudo mkdir /var/log/jochre
sudo chown -R tomcat /var/log/jochre
sudo chgrp -R tomcat /var/log/jochre
sudo chmod -R 774 /var/log/jochre
</pre>

Then restart Tomcat:
<pre>
sudo systemctl restart tomcat
</pre>


Deploy the generated web application to Tomcat, e.g. on the Tomcat manager, by adding a /jochreoc context, with a path to:
/my_path/jochre/jochre_web/target/jochre-web-X.X.X

