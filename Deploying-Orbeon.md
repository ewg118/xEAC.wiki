[Orbeon](http://www.orbeon.com) is a the XForms processor that handles the creation and publication of EAC-CPF documents as well as all of the pipelines that form the public user interface of xEAC (including data exports and visualizations).

[Download](http://www.orbeon.com/download) the latest free, open source Orbeon Community Edition (CE) zip file. Within the root folder in this zip file, you'll find orbeon.war. Extract orbeon.war and place in the Tomcat webapps folder.

$TOMCAT_HOME = `/var/lib/tomcat7`

Two minor configurations need to be applied to Orbeon.
* Allow symlinks within the Orbeon webapp directory structure:
  * Create orbeon.xml in $TOMCAT_HOME/conf/Catalina/localhost
  * Insert the following XML fragment (substituting ”/var/lib/tomcat7” with $TOMCAT_HOME if necessary):
    `<Context path="/orbeon" docBase="/var/lib/tomcat7/webapps/orbeon" allowLinking="true"/>`
  * Save the file.

* Set the plain theme:
  * Edit $TOMCAT_HOME/webapps/orbeon/WEB-INF/resources/config/properties-local.xml.template, insert within `<properties>`:
    `<property as="xs:anyURI" name="oxf.epilogue.theme" value="oxf:/config/theme-plain.xsl"/>`
  * Save file. Rename properties-local.xml.template to properties-local.xml.

Finally, restart Tomcat for these changes to take effect: `sudo service tomcat7 restart`