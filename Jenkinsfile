pipeline {
    agent any

    stages {
        stage('clone') {
            steps {
              git branch: 'main', url: 'https://github.com/Ajaykumarsankula/terraform-updates.git'
            }
        }
        stage('init') {
            steps {
                dir('day-2-terraform') {
                    sh 'terraform init'
                 }
            }
        }
         stage('plan') {
            steps {
                dir('day-2-terraform') {
                    sh 'terraform plan'
                 }
            }
        }
         stage('apply') {
            steps {
                dir('day-2-terraform') {
                    sh 'terraform apply -auto-approve'
                 }
            }
        }
    }
}
