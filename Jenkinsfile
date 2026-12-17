pipeline {
    agent none

    stages {
        stage('Parallel Remote Builds') {
            parallel {
                stage('Build on Agent 1') {
                    agent {
                        label 'linux-agent-1'
                    }
                    steps {
                        echo 'Building on Agent 1'
                        sh 'hostname'
                        sh 'whoami'
                        sh 'java -version'
                        sh 'sleep 10'
                        sh 'echo Agent 1 Build Completed'
                    }
                }

                stage('Build on Agent 2') {
                    agent {
                        label 'linux-agent-2'
                    }
                    steps {
                        echo 'Building on Agent 2'
                        sh 'hostname'
                        sh 'whoami'
                        sh 'java -version'
                        sh 'sleep 10'
                        sh 'echo Agent 2 Build Completed'
                    }
                }
            }
        }
    }
}
