A good practice in DevOps is to integrate your tools with each other. In our case, one step can be to integrate Jenkins with Slack and have your builds sending notifications to Slack. The notification could contain the build progress and its final status: passed or failed.

[Slack Notification](https://plugins.jenkins.io/slack) is the plugin you'll have to install. [Here](https://github.com/valentinabojan/jenkins-pipeline-workshop/wiki/Install-a-Jenkins-plugin) you can find the steps to install a Jenkins plugin.

Before start using the plugin, we need to do some configurations. First, we need to create an `Incoming WebHook` on Slack and specify the channel where Jenkins will send notifications. You can have a dedicated channel only for these notifications. After creating the `Incoming WebHook`, you'll get a webhook URL. Save it for now.

You'll have to use the previous webhook URL when configuring the `Slack Notification` plugin. From security point of view, it's not a good idea to specify the webhook URL as clear text. The recommended approach is to use store the webhook URL using the `Jenkins credentials` and refer to that credential when configuring the plugin.

[Here](https://github.com/valentinabojan/jenkins-pipeline-workshop/wiki/Credentials) you can find how to create `Jenkins credentials`.



