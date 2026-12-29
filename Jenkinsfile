// Jenkins pipeline for my Playwright + Pytest tests
// runs the pytest basics first, then the playwright tests and keeps the report

pipeline {
    agent any

    parameters {
        choice(name: 'BROWSER', choices: ['chrome', 'firefox'], description: 'browser to run on')
        string(name: 'MARKER', defaultValue: 'smoke', description: 'pytest marker, leave empty to run all')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                sh 'python3 -m venv venv'
                sh '. venv/bin/activate && pip install -r requirements.txt'
                sh '. venv/bin/activate && playwright install chromium firefox'
            }
        }

        stage('Pytest basics') {
            steps {
                dir('pytestDir') {
                    sh '. ../venv/bin/activate && pytest -v'
                }
            }
        }

        stage('Playwright tests') {
            steps {
                dir('playwright') {
                    // the json in git only has dummy logins, the real one is saved in jenkins as a secret file
                    withCredentials([file(credentialsId: 'rsa-credentials', variable: 'CREDS')]) {
                        sh 'cp $CREDS data/credentials.json'
                    }
                    // no screen inside jenkins, so the browser runs headless here
                    script {
                        def markerOpt = params.MARKER ? "-m ${params.MARKER}" : ''
                        sh ". ../venv/bin/activate && pytest --browser_name ${params.BROWSER} --headless ${markerOpt} -n 2 --html=report.html --self-contained-html --junitxml=results.xml"
                    }
                }
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'playwright/results.xml'
            archiveArtifacts artifacts: 'playwright/report.html', allowEmptyArchive: true
        }
    }
}
