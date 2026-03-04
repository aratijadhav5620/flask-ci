pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/aratijadhav5620/flask-ci'
            }
        }

        stage('Setup Python & Install Dependencies') {
            steps {
                sh '''
                python3 -m pip install --upgrade pip
                pip3 install -r examples/celery/requirements.txt
                pip3 install pytest
                '''
            }
        }

        stage('Run Tests') {
            steps {
               sh 'python3 -m pytest test_ci.py'
            }
        }

        stage('Dummy Step') {
            steps {
                sh 'echo "CI is running successfully"'
            }
        }
    }
}