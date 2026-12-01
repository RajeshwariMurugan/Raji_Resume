
pipeline {
    agent any

    stages {
        stage('Check Resume') {
            steps {
                script {
                    if (!fileExists('resume.pdf')) {
                        error 'resume.pdf not found!'
                    }
                    echo 'Resume PDF found successfully!'
                }
            }
        }
    }
}
