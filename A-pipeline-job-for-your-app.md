To enable CI/CD for your application you will need to add a more complex logic in your Jenkinsfile.

When writing a Jenkinsfile, it is recommended to follow the same clean code principles as you apply when writing regular code for your application.

To keep things organised and clean, you will create a separate stage for every feature you want to have in your pipeline. For sure you'll want to build and test your application. To do this, you'll add at least 2 stages in the Jenkinsfile: one for building and the other for testing the application. You should even split your testing and have different stages for running the unit, integration, end to end tests. For sure you'll need to package the application, publish the artifacts to an external repository and install it somewhere. You can automate all these actions as stages in your pipeline.

## Build your application

Add the following stage in the `Jenkinsfile` and don't forget to commit your latest changes:

```gradle
stage('Build') {
    steps {
        withMaven(maven: 'maven-installation', mavenSettingsConfig: 'maven-settings.xml') {
            sh 'mvn -DskipTests clean package'
        }
    }
}
```

This will build the application, but will skip the tests execution.

Let's trigger a build of your Jenkins job and see what happens.

![Console output after first Build stage execution](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/create-pipeline-for-app/console-output-after-build-stage-mvn-error.png)

As you can see in the Console output, something went wrong and it was because Jenkins doesn't know about maven. To fix this, you'll have to install the `Pipeline Maven Integration` Jenkins plugin. See [here](https://github.com/valentinabojan/jenkins-pipeline-workshop/wiki/Install-a-Jenkins-plugin) how to achieve this. [Here] you can find how to use this new plugin.

For it to work, you'll need to add a new Maven installation:
* go to `Jenkins -> Manage Jenkins -> Global Tool Configuration`
* go to `maven` section
* click `Add Maven`
* give a name for the installation (e.g. `maven-installation`)
* keep all the other default values
* `Save` the configuration

![Add Maven installation](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/create-pipeline-for-app/add-maven-installation.png)

You'll need to specify a Maven `settings.xml` file, too:
* go to `Jenkins -> Manage Jenkins -> Managed files`
* `Add a new Config`
* select `Global Maven settings.xml`
* give it a name in the `ID` field (e.g. `maven-settings.xml`)
* keep all the default values
* `Save`

![Add Maven Settings file](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/create-pipeline-for-app/add-maven-settings-file.png)

Let's trigger another build.

## Test your application

Add the following stage in the `Jenkinsfile` and don't forget to commit your latest changes:

```gradle
stage('Test') {
    steps {
        withMaven(maven: 'maven-installation', mavenSettingsConfig: 'maven-settings.xml') {
            sh 'mvn test'
        }
    }
}
```
## Define environment variables

You can notice that you duplicated some strings here and there in your `Jenkinsfile`. Wouldn't be a good idea to extract `maven-installation` and `maven-settings.xml` into some variables?

Use the `environment` directive to define 2 new environment variables: 

```gradle
environment {
    MAVEN_INSTALLATION = 'maven-installation'
    MAVEN_SETTINGS_CONFIG = 'maven-settings.xml'
}
```
Then, you can replace

```gradle
withMaven(maven: 'maven-installation', mavenSettingsConfig: 'maven-settings.xml') {
```

with

```gradle
withMaven(maven: MAVEN_INSTALLATION, mavenSettingsConfig: MAVEN_SETTINGS_CONFIG) {
```

## Jenkinsfile preview

Your `Jenkinsfile` should now look like this:

```gradle
pipeline {
    agent any

    environment {
        MAVEN_INSTALLATION = 'maven-installation'
        MAVEN_SETTINGS_CONFIG = 'maven-settings.xml'
    }

    stages {
        stage('Build') {
            steps {
                withMaven(maven: MAVEN_INSTALLATION, mavenSettingsConfig: MAVEN_SETTINGS_CONFIG) {
                    sh 'mvn -DskipTests clean package'
                }
            }
        }

        stage('Test') {
            steps {
                withMaven(maven: MAVEN_INSTALLATION, mavenSettingsConfig: MAVEN_SETTINGS_CONFIG) {
                    sh 'mvn test'
                }
            }
        }
    }
}
```