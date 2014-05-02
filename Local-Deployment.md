To deploy new WAR files to OBA Tampa server, use the environment set up on the .45 development machine.
Then, build the projects using the instructions at the primary [OBA Developer Installation page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Developer-Guide) (be sure to follow the instructions for building the Google Web Toolkit components).

For the onebusaway-transit-data-federation webapp, onebusaway-api-webapp, and the onebusaway-webapp projects, you'll need to right-click on each and do "Export->WAR file".  Select a place to save the WAR file on your local computer, and select the option to "Optimize for Tomcat v6".  Rename the file `onebusaway-api-webapp.war` to `api.war`.

Remote desktop into the .41 machine.

Stop the Tomcat server by right-clicking on the `OneBusAway - Tomcat port 80` icon in the lower-right hand corner of the screen and then clicking `Stop service`.  Wait for the service to stop.

Delete the current WAR files and folders for onebusaway-transit-data-federation webapp, onebusaway-api-webapp (the `api` folder), and the onebusaway-webapp from the server directory `C:\Program Files\Apache Software Foundation\Tomcat 6.0\webapps`.  Place the 3 new WAR files in this directory, and unzip all 3 WAR file using 7-zip (right click->7-Zip->Extract to "X") to their respective folder names (e.g., `onebusaway-webapp` for onebusaway-webapp.war).  Then re-start Tomcat by right-clicking on the `OneBusAway - Tomcat port 80` icon in the lower-right hand corner of the screen and then clicking `Start service`.  This may take several minutes for the server to initialize and the website to come back up.  If 10 minutes or more have passed without a response, please check the Tomcat error log at `C:\Program Files\Apache Software Foundation\Tomcat 6.0\logs`.

Repeat the above process for the .42 and .43 machines.

