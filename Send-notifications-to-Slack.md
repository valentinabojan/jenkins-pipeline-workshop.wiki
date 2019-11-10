A good practice in DevOps is to integrate your tools with each other. In our case, one step can be to integrate Jenkins with Slack and have your builds sending notifications to Slack. The notification could contain the build progress and its final status: passed or failed.

## Install Slack Notification plugin

[Slack Notification](https://plugins.jenkins.io/slack) is the plugin you'll have to install. [Here](https://github.com/valentinabojan/jenkins-pipeline-workshop/wiki/Install-a-Jenkins-plugin) you can find the steps to install a Jenkins plugin.

## Configure Slack to use the JenkinsCI app

Before start using the plugin, we need to do some Slack configurations:
- create a Slack channel (eg. jenkins-pipeline-workshop)
- go to `Customize Slack`
- go to `Configure Apps` -> `Apps`
- select `Jenkins CI` app
- click `Add to Slack`
- choose the newly created channel and click `Add Jenkins CI integration`
- copy the generated token

You'll have to use the generated token when configuring the `Slack Notification` plugin. From security point of view, it's not a good idea to specify the token as clear text. The recommended approach is to use store it using the `Jenkins credentials` and refer to that credential when configuring the plugin. [Here](https://github.com/valentinabojan/jenkins-pipeline-workshop/wiki/Credentials) you can find how to create `Jenkins credentials`.

## Configure Slack Notification plugin

Let's configure the `Slack notification` plugin:
- go to `Jenkins` -> `Manage Jenkins` -> `Configure System`
- go to  -> `Slack` section
- complete your Slack workspace
- select the previously created `Slack integration` credential
- test the connection
- if success, save the configuration

![Configure Slack Plugin](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/slack/configure-slack-plugin.png)

## Send notifications to Slack from your Jenkins build

You send have each one of the stages you configured in the Jenkins pipeline sending notifications to slack. This will keep track of the build progress.

Most probably, your `Build` stage currently looks like this:
```
stage('Build') {
    steps {
        withMaven(maven: MAVEN_INSTALLATION, mavenSettingsConfig: MAVEN_SETTINGS_CONFIG) {
            sh 'mvn -DskipTests clean package'
        }
    }
}
```

You'll have to call the `slackSend` method to whenever you want to send a notification to Slack. You can pass the message as parameter, but also some additional details, such as a color for that message. This is a valid code to fulfil this purpose.
```
slackSend message: 'Build stage', color: '#0000ff'
```

However, in most cases, you'll want to send more details in the notification, such as the build number, the job name, the branch for which the build was executed, the failure reason etc.

The available Jenkins environment variables can cover most of these details. If you want to have a look at all available environment variable, just add the following line in one of the stages from the Jenkins pipeline:
```
sh 'printenv'
```

One example of more detailed notification for your `Build` stage could be the following:
```
stage('Build') {
    steps {
        withMaven(maven: MAVEN_INSTALLATION, mavenSettingsConfig: MAVEN_SETTINGS_CONFIG) {
            sh 'mvn -DskipTests clean package'
        }
        script {
            statusComment = "[${env.JOB_NAME}] <${env.BUILD_URL}|#${env.BUILD_NUMBER}> ${env.STAGE_NAME} stage completed succesfully for ${env.GIT_BRANCH}"
            slackSend message: statusComment, color: '#0000ff'
        }
    }
}
```








