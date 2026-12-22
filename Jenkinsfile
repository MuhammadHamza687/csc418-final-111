pipeline {
    agent any

    environment {
        NAME   = 'shopcalc-111'
        IMAGE  = "shopcalc-111:${BUILD_NUMBER}"
        REG_NO = 'FA23-BSE-111'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }
        stage('Approval') {
            options { timeout(time: 5, unit: 'MINUTES') }
            steps { input message: "Deploy build #${BUILD_NUMBER}?", ok: 'Deploy' }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $NAME || true
                    docker run -d --name $NAME -p 8111:8080 -e REG_NO=$REG_NO $IMAGE
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    curl -fsS "http://localhost:8111/score?x=5" | grep -x 32
                    curl -fsS "http://localhost:8111/score?x=10" | grep -x 57
                '''
            }
        }
    }

    post {
        success { echo "SUCCESS: ${IMAGE} is running on port 8111" }
        failure { echo 'FAILED: check the log of the red stage' }
        always  { sh 'docker image prune -af || true' }
    }
}
