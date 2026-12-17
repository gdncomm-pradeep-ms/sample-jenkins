pipeline {
  agent any
  parameters {
    choice(name: 'RELEASE_TYPE', choices: ['Build branch', 'Google release', 'Huawei release'], description: 'What to build')
    booleanParam(name: 'UPLOAD_TO_FIREBASE', defaultValue: true, description: 'Fake upload')
  }
  stages {
    stage('Setup') {
      steps { 
        echo 'Checkout and prepare the version'
        echo '>>test1 branch<<'
      }
    }
    stage('Build & Test Code') {
      when { expression { params.RELEASE_TYPE == 'Build branch' } }
      steps { sh 'echo "assemble and run tests"' }
    }
    stage('Analysis') {
      steps { echo 'Sonar scan would run here' }
    }
    stage('Deploy') {
      when { expression { params.RELEASE_TYPE != 'Build branch' } }
      steps {
        echo "Release: ${params.RELEASE_TYPE}"
        script {
          if (params.UPLOAD_TO_FIREBASE) { echo 'Firebase upload would run here' }
        }
      }
    }
  }
}
