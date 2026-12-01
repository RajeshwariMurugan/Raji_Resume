
stage('Send Resume to HRs') {
    steps {
        script {
            def hrEmails = [
                'akshayakarthik1228@gmail.com',
                'rajeshwari4009@gmail.com.com',
                'rajeshwarimp1830@@example.com'
            ]

            for (email in hrEmails) {
                emailext(
                    to: email,
                    subject: 'Application for Automation Role',
                    body: '''Hello,

I am interested in the DevOps Engineer opportunity.

Please find my resume attached.

Thank you,
Candidate''',
                    attachmentsPattern: 'Test Automation Engineer  (Java & Selenium)  Brochure_Tnagar.pdf'
                )
            }
        }
    }
}
