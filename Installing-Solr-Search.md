https://www.digitalocean.com/community/tutorials/how-to-install-solr-on-ubuntu-14-04

    sudo apt-get update
    sudo apt-get -y install openjdk-7-jdk --fix-missing
    java -version

    sudo mkdir /usr/java
    sudo ln -s /usr/lib/jvm/java-7-openjdk-amd64 /usr/java/default
    sudo apt-get -y install solr-tomcat

For the purposes of this tutorial, we assume that OSCI is installed at `osci.app`.

Check to make sure that Solr is successfully installed by visiting here:  
http://osci.app:8080/solr/admin/ping

Check what version of Solr you've installed here:  
http://osci.app:8080/solr/admin/registry.jsp

ApacheSolr is compatible with several. We’ll assume you have 3.x

Copy all 11 files in `/sites/all/modules/apachesolr/solr-conf/solr-3.x` to `/etc/solr/conf`.  
To be safe, make a backup of the files which are to be overridden:
- elevate.xml
- mapping-ISOLatin1Accent.txt
- protwords.txt
- schema.xml
- solrconfig.xml
- stopwords.txt
- synonyms.txt

You’ll need to reload the sole instance. There are several ways to do it, the easiest is probably to install the tomcat manager.

    sudo apt-get -y install tomcat6-admin

You will need to add a user to `/etc/tomcat6/tomcat-users.xml`
You might need to `sudo chmod` that file first

Example admin user:

    <tomcat-users>
      <role rolename="manager"/>
      <user username="admin" password="admin" roles="manager"/>
    </tomcat-users>



    sudo service tomcat6 restart

http://osci.app:8080/manager/html
Login with the user

Click reload on solr

Change the url of the localhost server to wherever your server is located

In Drupal, go to Modules > Apache Solr framework > Default Index > Index all queued content.

Wait, refresh. Verify that all items were indexed.
Try searching in http://osci.app:8080/solr/admin/
