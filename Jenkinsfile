pipeline {
  agent any
  stages {
    stage('Recuperation du code') {
      steps {
        echo 'Recuperation du projet depuis GitHub'
        checkout scm
      }
    }
    stage('Construction de l image Docker') {
      steps {
        sh 'docker build -t projet-devops:latest .'
      }
    }
    stage('Deploiement Docker') {
      steps {
        sh 'docker rm -f projet-devops-container || true'
        sh 'docker run -d --name projet-devops-container -p 8082:80 projet-devops:latest'
      }
    }
  }
  post {
    success { echo 'Deploiement termine avec succes !' }
    failure { echo 'Une erreur est survenue dans le pipeline.' }
  }
}
