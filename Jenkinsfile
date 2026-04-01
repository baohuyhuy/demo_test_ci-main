pipeline {
  agent {
    docker {
      image 'python:3.10'
    }
  }

  stages {
    stage('CI') {
      when {
        anyOf {
          branch 'main'
          // Pull requests (Multibranch / GitHub Branch Source)
          expression { env.CHANGE_ID != null }
        }
      }
      stages {
        stage('Install dependencies') {
          steps {
            sh '''
              python -m pip install --upgrade pip
              if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
            '''
          }
        }

        // GitHub Actions: continue-on-error: true
        stage('Lint with Ruff') {
          steps {
            catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
              sh '''
                pip install ruff pytest coverage
                ruff --format=github --target-version=py310 .
              '''
            }
          }
        }

        stage('Test with pytest') {
          steps {
            sh 'coverage run -m pytest -v -s'
          }
        }

        stage('Generate coverage report') {
          steps {
            sh 'coverage report -m'
          }
        }
      }
    }
  }
}
