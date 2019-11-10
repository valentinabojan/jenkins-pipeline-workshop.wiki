There can be actions that you want full control over them. Deploying your application to a production environment can be such an example. You want to decide when to trigger this action, but you also want to have it as a part of you automated pipeline process.

The `input` step can be a good solution in such cases. It pauses the pipeline execution and allows the user to interact with the paused build. The user can decide to `proceed` or `abort` the build.

Below there is an example of a stage containing an interactive step. It accepts as parameter the message that is displayed to the user.

```groovy
stage('Deploy') {
    input{
        message 'Do you want to deploy?'
    }
    steps {
        echo 'Deploying application...'
    }
}
```

Trigger a new build after you added this new stage in the `Jenkinsfile`. Now your build will look like this:

![Interactive step to deploy](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/interactive-step/interactive-step-to-deploy.png)

Let's decide to `proceed` with the build execution and look in the `Console output` of the current build. You will see the user who took the `proceed` decision and the `Deploying application...` printed line, simulating the deploying process. For the sake of this tutorial, we've just printed something to standard output, but this can be easily replaced with any deployment logic.

![Console output after proceed with deploy](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/master/images/interactive-step/console-output-after-proceed-with-deploy.png)