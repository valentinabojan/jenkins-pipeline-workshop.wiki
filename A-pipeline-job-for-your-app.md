To enable CI/CD for your application you will need to add a more complex logic in your Jenkinsfile.

When writing a Jenkinsfile, it is recommended to follow the same clean code principles as you apply when writing regular code for your application.

To keep things organised and clean, you will create a separate stage for every feature you want to have in your pipeline. For sure you'll want to build and test your application. To do this, you'll add at least 2 stages in the Jenkinsfile: one for building and the other for testing the application. You should even split your testing and have different stages for running the unit, integration, end to end tests. For sure you'll need to package the application, publish the artifacts to an external repository and install it somewhere. You can automate all these actions as stages in your pipeline.

## Build your application

Add the following stage in the `Jenkinsfile` and don't forget to commit your latest changes:

```
stage('Build') {
    steps {
        sh 'mvn -DskipTests clean package'
    }
}
```

This will build the application, but will skip the tests execution.

Let's trigger a build of your Jenkins job and see what happens.

![Console output after first Build stage execution](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/create-pipeline-for-app/console-output-after-build-stage-mvn-error.png)

As you can see in the Console output, something went wrong and it was because Jenkins doesn't know about maven. To fix this, you'll have to install a Jenkins plugin.

* go to `Jenkins -> Manage Jenkins -> Manage Plugins`
* select `Available` tab
* search for `mvn`
* you will find 1 result: `Pipeline Maven Integration`
* select this plugin
* click `Download now and install after restart`
* click `Restart Jenkins when installation is complete and no jobs are running`

![Console output after first Build stage execution](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/create-pipeline-for-app/install-maven-plugin.png)






