You can use block-scoped steps like `retry` or `timeout` in a stage, but you can also use those steps across the whole build using the `wrappers` section.

```
pipeline {
    agent any
    
    wrappers {
       retry(3)
       timeout time:5, units:'MINUTES'
    }
    
    stages {
        stage('build') {
            sh 'run-build.sh'
        }
    }
}
```
