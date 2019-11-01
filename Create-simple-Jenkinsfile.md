Create a `Jenkinsfile` file in the root of your `sprint-petclinic` project.

It will contain some basic steps for now. Copy the lines below in your file:

```gradle
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'echo "Hello World"'
                echo 'Hello again'
            }
        }
    }
}
```

This is the declarative syntax of the Jenkins Pipeline, where everything must be enclosed within a `pipeline` block.

Inside the `pipeline` block we can use different `Sections` and `Directives`.

`agent` is such a section. It specifies where the entire Pipeline, or a specific stage, will execute in the Jenkins environment. We specified `any` as value for the `agent`, meaning that the pipeline will be executed on any available agent.

`stages` is another required section. It contains one or more `stage` directives and is where the work described by a Pipeline will be located. In our first example, we only have one `stage` directive, called `Build`.


`stage` directive will contain a `steps` section, but it may also have an optional `agent` section, or other stage-specific directives. In our case, it has one `steps` section.

`steps` section has the the actual logic that will be executed. In the example above, we added 2 commands that will print out to standard output. As you can see, we can use the `sh` or directly the `echo` Jenkins steps.






