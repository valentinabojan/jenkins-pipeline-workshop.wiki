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











