## Overview:
The JaCoCo plugin provides code coverage metrics for Java code via integration with JaCoCo. 
It can supply 2 useful tasks for our gradle project:
* jacocoTestReport - Generates coverage report from tests
* jacocoTestCoverageVerification - Verifies code coverage metrics based on specified rules for the test task.

In this project we will use only jacocoTestReport.

[More about JaCoCo..](https://docs.gradle.org/1.6-rc-1/userguide/jacoco_plugin.html)

## Usage:
To run the coverage report on every test we need to import the plugin to the subproject in the Main `build.gradle`.

```
subprojects {
    apply plugin: 'jacoco'
    ...
}
```

Now when a `gradle test` is executed the reports will be generated in every project as `build/jacoco/test.exec`. 

Also when running `gradle sonarqube` (it runs test first automatically) these results we will immediately visible at coverage results.

