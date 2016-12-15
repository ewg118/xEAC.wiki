#xEAC Installation and Usage Guide

#Deployment
The application can be deployed on any platform, but a stable Linux server distribution with a well-maintained package manager is recommended. Since the Harvester test server is Ubuntu 14.04 LTS, the following instructions are specific to deploying in Ubuntu, but the steps apply generally to any platform capable of running the Apache Tomcat servlet container.

1. [Installing Tomcat](https://github.com/ewg118/xEAC/wiki/Installing-Tomcat)
1. [Deploying Orbeon](https://github.com/ewg118/xEAC/wiki/Deploying-Orbeon)
1. [Deploying Solr](https://github.com/ewg118/xEAC/wiki/Deploying-Solr)
1. [Deploying eXist](https://github.com/ewg118/xEAC/wiki/Deploying-eXist)
1. [Cloning the xEAC Github Repository](https://github.com/ewg118/xEAC/wiki/Cloning-the-xEAC-Github-Repository)
1. [Tomcat Authentication (Optional, but recommended for production)](https://github.com/ewg118/xEAC/wiki/Tomcat-Authentication)
1. [Deploying Fuseki (Optional)](https://github.com/ewg118/xEAC/wiki/Deploying-Fuseki)

After following the preceding instructions, restart Tomcat. After the restart, proceed with the Instructions for the First Run of xEAC.

# Interfaces
xEAC contains an administrative interface for creating, editing, and publishing EAC-CPF records and a public user interface delivered with Orbeon XPL pipelines. The public user interface at the moment includes an index and a browse page, derived from Solr search results. The individual record pages derived from EAC-CPF records in eXist XML database and serialized into HTML5 with Orbeon. Alternative serializations are available in other models.

## Administrative
* Administrative Home
* EAC-CPF Editor
* xEAC Settings