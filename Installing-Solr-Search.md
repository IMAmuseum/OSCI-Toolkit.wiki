The search functionality of OSCI requires [Apache Solr](https://en.wikipedia.org/wiki/Apache_Solr) to be installed on your server. There are several ways to install Solr, depending on your environment. Here, we will assume that you are running an Ubuntu server, and we will install Solr wrapped in [Apache Tomcat](http://tomcat.apache.org/). Once you are more comfortable with Solr and other services, you can certainly explore other options. Please feel free to edit this wiki page with any additional information.

First, we will follow [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-solr-on-ubuntu-14-04) to update our Java Development Kit and install the `solr-tomcat` package. Open terminal, SSH to your server, and run the following commands:

    sudo apt-get update
    sudo apt-get -y install openjdk-7-jdk --fix-missing
    java -version

    sudo mkdir /usr/java
    sudo ln -s /usr/lib/jvm/java-7-openjdk-amd64 /usr/java/default
    sudo apt-get -y install solr-tomcat

For this tutorial, we assume that your OSCI instance is located at `osci.app`.

Quick check to make sure that Solr is successfully installed by visiting here:  
http://osci.app:8080/solr

Find what version of Solr you've installed here:  
http://osci.app:8080/solr/admin/registry.jsp

Drupal's [ApacheSolr](https://www.drupal.org/project/apachesolr) module is compatible with several versions of Solr. We’ll assume you have `3.x`  

Copy all 11 files in `/sites/all/modules/apachesolr/solr-conf/solr-3.x` to `/etc/solr/conf`.  
To be safe, make a backup of any files which would be overridden.

If you've installed a different version of Solr, you will need to copy files from a different `solr-conf` subfolder. The total number of files you'll need to copy might change. `solr-1.4` for instance, has only three files. In all cases, you will need to copy over all the files in the folder.

Next, you will need to reload the Solr instance. There are several ways to do it, but the easiest route is probably via the Tomcat admin panel. Run the following command to install the Tomcat manager:

    sudo apt-get -y install tomcat6-admin

You will now need to add a user to `/etc/tomcat6/tomcat-users.xml`
You might need to `sudo chmod` that file first to make it editable.

Example admin user:

    <tomcat-users>
      <role rolename="manager"/>
      <user username="admin" password="admin" roles="manager"/>
    </tomcat-users>

After modifying and saving `tomcat-users.xml`, you must restart the Tomcat service:

    sudo service tomcat6 restart

Access the Tomcat manager panel here:  
http://osci.app:8080/manager/html

Login with the user you just created.
Click the `Reload` command on the `/solr` application.
Give it a minute or so to restart, just in case.

Now, you must verify that the new schema is loaded correctly. 

Change the url of the localhost server to wherever your server is located

In Drupal, go to Modules > Apache Solr framework > Default Index > Index all queued content.

Wait, refresh. Verify that all items were indexed.
Try searching in http://osci.app:8080/solr/admin/
