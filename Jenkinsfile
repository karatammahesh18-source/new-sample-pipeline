pipeline {
  agent any
  stages {
    stage('code') {
      steps {
        echo 'plan'
      }
    }

    stage('devlop') {
      parallel {
        stage('devlop') {
          steps {
            echo 'to devlop'
          }
        }

        stage('test') {
          steps {
            echo 'scans'
          }
        }

        stage('security') {
          steps {
            echo 'checking'
          }
        }

        stage('deploy') {
          steps {
            echo 'result'
          }
        }

        stage('monitor') {
          steps {
            echo 'metrics'
          }
        }

      }
    }

  }
}