The Jenkinsfile for a a real application can become really complex. It will contain logic for multiple stages and steps, integrations with different external tools, trigger for extra jobs and so on. [This](https://github.com/valentinabojan/jenkins-pipeline-workshop/blob/2fdd9d0c591fb48664d14d05fd1a8b3a9c3fa4bc/Jenkinsfile) is an example of how a not so complex Jenkinsfile can look like.

Even if it's infrastructure code it should be treated as normal production code. Same clean code principles apply when writing a Jenkinsfile too.

This being said, we should apply all necessary practices to keep our Jenkinsfile as clean (simple and short) as possible.

We already have 2 functions defined there. Let's start by extracting some more functions, each one of them corresponding to logic done inside the stages.

You can easily create 3 functions for the `Build`, `Test`, and `Deploy` stages as following:

```
buildApplication() {
    sh 'mvn -DskipTests clean package'
}

runAllTests() {
    sh 'mvn test'
}

deployApplication() {
    echo "Deploying application..."
}
``` 