
pipeline {
    agent any

    stages {
        stage('Check Resume') {
            steps {
                script {
                    if (!fileExists('Test Automation Engineer  (Java & Selenium)  Brochure_Tnagar.pdf
')) {
                        error 'resume.pdf not found!'
                    }
                    echo 'Resume PDF found successfully!'
                }
            }
        }
    }
}
