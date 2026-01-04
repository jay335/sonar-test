node('sonar-agent') {

    stage('Checkout') {
        checkout scm
    }

    stage('SonarQube Analysis') {
        withSonarQubeEnv('sonarqube-local') {
            sh '''
            dotnet sonarscanner begin /k:"sonar-test-project"
            dotnet build
            dotnet sonarscanner end
            '''
        }
    }
}
