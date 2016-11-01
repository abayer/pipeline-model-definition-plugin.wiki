You can define triggers, parameters and other job properties for your Declarative Pipelines using the `triggers`, `parameters` and `jobProperties` sections.

# Triggers

```
pipeline {
    agent any
    
    triggers {
        cron '@daily'
    }
    
   ...
}
```

# Parameters

```
pipeline {
    agent any
    
    parameters {
        booleanParam(defaultValue: true, description: '', name: 'flag')
    }
    
    stages {
        stage("foo") {
            steps {
                echo "flag: ${env.FLAG}"
            }
        }
    }
}
```

# Other job properties

```
pipeline {
    agent any
    
    jobProperties {
        buildDiscarder(logRotator(numToKeepStr:'5'))
    }
    
    ...
}
```
