pipeline {
    agent any

    stages {
        stage('Git') {
            steps {
                echo 'code clone from git'
				git branch: 'main', url: 'https://github.com/bollanarasimhareddy/mindcircuit18d-narasimha.git'
            }
        }
    
		stage('maven') {
            steps {
                echo 'Build Aatifact'
				sh 'mvn clean install'
            }
        }
	
		stage('tomcat') {
            steps {
                echo 'Deploy to the container'
				deploy adapters: [tomcat9(alternativeDeploymentContext: '',
				credentialsId: 'tomcat-cred', 
				path: '', url: 'http://13.211.235.187:8090/')], contextPath: 'pipeline-cicd', war: '**/*.war'
            }
        }
	
	}
}
