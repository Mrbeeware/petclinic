pipeline {
    agent any

    stages {
        stage('git clone') {
            steps {
                cleanWs()
                git branch: 'main', url: 'https://github.com/Mrbeeware/petclinic.git'
                sh "ls -la"
            }
        }
        stage('docker build') {
            steps {
                sh "docker build -t 17062000/petclinic-new:latest ."
            }
        }
        stage('docker push'){
            steps{
                withCredentials([usernamePassword(credentialsId: 'docker_hub_secret', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    sh "docker login -u ${USER} -p ${PASS}"
                    sh "docker push 17062000/petclinic-new:latest"
                }
            }
        }
    }
}
