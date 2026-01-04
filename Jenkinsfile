node('sonar-agent') {

    stage('Checkout') {
        checkout scm
    }

    stage('SonarQube Analysis') {
        withSonarQubeEnv('sonarqube-local') {
            sh '''
            sonar-scanner \
            -Dsonar.projectKey=sonar-test-project \
            -Dsonar.sources=.
            '''
        }
    }
}
