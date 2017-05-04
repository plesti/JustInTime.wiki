### Setup:
Pre requirement: A Java installed to the local machine.  
+  First download the sonarqube to the local machine from [the sonarqube webpage.](https://www.sonarqube.org/)  
+  Follow the installing instructions, then run: _./sonar.sh console_ (Linux / Mac) **or** _StartSonar.bat_ (Win).  
+  Now we should see our sonarqube under the [localhost.](http://localhost:9000/)  
If it works properly we now must add the sonarqube plugin to our Gradle the following way:  
_(You can find these instructions on the sonarqube website but it's not clear.)_  
   + -search for the _gradle.properties_ in the Gradle wapper directory and add the following:  
    `systemProp.sonar.host.url=http://localhost:9000`  
    `#----- Security (when 'sonar.forceAuthentication' is set to 'true')`  
    `systemProp.sonar.login=token`  
   + -search the _build.gradle_ in the projects main directory and add the following to the **TOP** of the file:  
    `plugins {`  
    `id "org.sonarqube" version "2.3"`  
    `}`  
   + -run _./gradlew sonarqube_ in the project directory.  
+  Now we should see our project under the [localhost.](http://localhost:9000/)  
  
## Usage:
After we see our project on the [localhost](http://localhost:9000/) we can see its status.  
+ Bugs:  
  The code probably doing something wrong, not that what we wanted.  
+ Vulnerablitys:  
  Insecurities in the code.  
+ Code smells:  
  It is a kind of suggestested refactoring.  
  
We can detect and eliminate this things. If we did it right, after a rebuild, some of them should  
disappear.

