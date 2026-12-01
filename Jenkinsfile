
pipeline {
    agent any

    stages {
        stage('Check Resume') {
            steps {
                script {
                    if (!fileExists('Seminars.pdf')) {
                        error 'Resume PDF not found!'
                    }
                    echo 'Resume PDF found!'
                }
            }
        }

        stage('Send Resume Email') {
            steps {
                script {
                    def hrEmails = [
                        'akshayakarthik1228@gmail.com',
                        'rajeshwarimp1830@gmail.com'
                    ]

                    for (email in hrEmails) {
                        emailext(
                            to: email,
                            subject: 'Application for DevOps Engineer Role',
                            body: '''Hello,

I am interested in the DevOps Engineer opportunity.

Please find my resume attached.

Thank you,
Candidate''',
                            attachmentsPattern: 'Seminars.pdf'
                        )
                    }
                }
            }
        }
    }
}
