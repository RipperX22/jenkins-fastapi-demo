
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "Branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/pip install -r requirements-dev.txt
                '''
            }
        }

        stage('Automated Tests') {
            steps {
                sh '.venv/bin/python -m pytest tests/ -v'
            }
        }

        stage('Package') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    zip -r app-package.zip app.py requirements.txt
                '''
                archiveArtifacts artifacts: 'app-package.zip',
                                 fingerprint: true
            }
        }
    }
}
