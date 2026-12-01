
pipeline {
    agent any

    stages {
        stage('Check Resume') {
            steps {
                script {
                    if (!fileExists('Test Automation Engineer  (Java & Selenium)  Brochure_Tnagar.pdf')) {
                        error 'Resume PDF not found!'
                    }
                    echo 'Resume PDF found!'
                }
            }
        }

        stage('Send Test Email') {
            steps {
                emailext(
                    to: 'rajeshwarimp1830@gmail.com',
                    subject: 'Resume Automation Test',
                    body: 'Hello! This is a test email from Jenkins.',
                    attachmentsPattern: 'Test Automation Engineer  (Java & Selenium)  Brochure_Tnagar.pdf'
                )
            }
        }
    }
}
