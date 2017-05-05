
***

# 1. Overview:
The JaCoCo plugin provides code coverage metrics for Java code via integration with JaCoCo. 
It can supply 2 useful tasks for our gradle project:
* jacocoTestReport - Generates coverage report from tests
* jacocoTestCoverageVerification - Verifies code coverage metrics based on specified rules for the test task.

In this project we will use only jacocoTestReport.

[More about JaCoCo..](https://docs.gradle.org/1.6-rc-1/userguide/jacoco_plugin.html)


***

# 2. Usage:
## 2.1. Coverage in SonarQube 
To run the coverage report on every test we need to import the plugin to the subproject in the Main `build.gradle`.

```
subprojects {
    apply plugin: 'jacoco'
    ...
}
```

Now when a `gradle test` is executed the reports will be generated in every project as `build/jacoco/test.exec`.
 
Also when running `gradle sonarqube` (it runs `gradle test` first automatically) these results we will immediately visible at coverage results.

[[images/coverage1.png]]

Shows aggregated coverage report:

[[images/coverage2.png]]

And beside the highlighted code corresponding to the coverage it gives useful coding advices too.

[[images/coverage3.png]]

## 2.2. HTML Coverage Report (optional)

JaCoCo is capable of generating coverage in from of a html with the task `gradle jacocoTestReport`. The default configuration generates only html report but it can be configured for other supported reports like xml and csv.

A basic configuration could look like this which generates only html report to the submodules build/reports/jacoco/html folder:
```
subprojects {
    jacocoTestReport {
        reports {
            xml.enabled false
            csv.enabled false
            html.enabled true
            html.destination "${project.buildDir}/reports/jacoco/html"
        }
    }
    ...
}
```

This task depends on the `gradle test`, as it processes test results. This can be run manually or we can add the dependencies to the Main `build.gradle`:

```
subprojects {
    test.finalizedBy(project.tasks.jacocoTestReport)
    jacocoTestReport.dependsOn(test)
    ...
}
```

This achieves that every `gradle test` is followed by a `gradle jacocoTestR` automatically creating html reports about coverage.
The `jacocoTestReport.dependsOn(test)` extends every `gradle jacocoTestR` with a preceding `gradle test`.

Image from html reports:

[[images/coverage4.png]]

[[images/coverage5.png]]
