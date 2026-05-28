pipeline {
  agent any

  environment {
    CONTAINER_NAME = "nestjs-app"
    IMAGE_NAME = "nestjs-image"
    EMAIL = "veeruk1119@gmail.com"
    PORT = "3000"
  }

  stages {
    stage('clone repo') {
      steps {
        git branch: 'main', url: 'https://github.com/Veeru0610/CI-CD-Pipeline-Using-Jenkins-GitHub-Webhook-Ubuntu-AWS-EC2-Docker-.git'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE_NAME .'
      }
    }

    stage('Stop & Remove Previous Container') {
      steps {
        sh '''
            docker stop $CONTAINER_NAME || true
            docker rm $CONTAINER_NAME || true
        '''
      }
    }

    
    stage('Docker Container Run') {
      steps {
        sh '''
            docker run -d -p ${PORT}:${PORT}
            --name $CONTAINER_NAME $IMAGE_NAME
        '''
      }
    }

    
    stage('Send Email Notification') {
      steps {
       emailext(
        subject: "NestJS App Deployed Successfully on EC2!",
        body: "Your Next JS app is Deployed! http://http://13.60.196.42:${PORT}/",
        to: "${EMAIL}"
       )
      }
    }
  }
}