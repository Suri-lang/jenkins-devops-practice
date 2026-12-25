pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        bat 'app.bat'
      }
    }

    stage('Test') {
      steps {
        echo 'Testing Application'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deployment'
      }
    }
  }

  post {
    success {
      echo 'Pipeline completed Successfully'
    }
    failure {
      echo 'Pipeline failed'
    }
  }
}

            
