pipeline {
  agent {
    docker {
      image 'maven:3.9.6-eclipse-temurin-17'
      args '-v /var/run/docker.sock:/var/run/docker.sock'
    }
  }

  environment {
    IMAGE_NAME = "lavanyags88/hello-spring"
    DOCKER_HUB_CRED = credentials('docker')
    DEPLOY_SERVER = "ubuntu@54.186.200.158"   // Replace with your EC2 app server IP
  }

  stages {

    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build & Test') {
      steps {
        sh 'mvn clean package -DskipTests=false'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh '''
          docker build -t $IMAGE_NAME:${BUILD_NUMBER} .
        '''
      }
    }

    stage('Push to Docker Hub') {
      steps {
        sh '''
          echo "$DOCKER_HUB_CRED_PSW" | docker login -u "$DOCKER_HUB_CRED_USR" --password-stdin
          docker push $IMAGE_NAME:${BUILD_NUMBER}
          docker logout
        '''
      }
    }

    stage('Deploy to EC2') {
      steps {
        sshagent(['ssh-key']) {
          sh '''
            ssh -o StrictHostKeyChecking=no $DEPLOY_SERVER "
              docker pull $IMAGE_NAME:${BUILD_NUMBER} &&
              docker stop hello-spring || true &&
              docker rm hello-spring || true &&
              docker run -d -p 80:8080 --name hello-spring $IMAGE_NAME:${BUILD_NUMBER}
            "
          '''
        }
      }
    }
  }

  post {
    success {
      echo "✅ Deployment completed successfully!"
    }
    failure {
      echo "❌ Build failed! Check logs in Jenkins."
    }
  }
}
