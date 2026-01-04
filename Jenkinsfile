node('sonar-agent') {

    stage('Checkout') {
        checkout scm
    }

    stage('SonarQube Analysis') {  
       withSonarQubeEnv('sonarqube-local') {
            sh '''
            export DOTNET_ROOT=/opt/dotnet
            export PATH=$DOTNET_ROOT:$HOME/.dotnet/tools:$PATH

            dotnet --version
            dotnet sonarscanner begin /k:"sonar-test-project"
            dotnet build
            dotnet sonarscanner end
            '''
        }
    }
}
