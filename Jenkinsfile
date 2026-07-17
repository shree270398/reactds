pipeline {

    agent any

    environment {
        IMAGE = "shree270398/reactds"
        TAG = "v1"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/shree270398/reactds.git'
            }
        }

        stage('Check Node') {
    steps {
        sh '''
        node -v
        npm -v
        '''
    }
}

        stage('Install') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'USER',
                        passwordVariable: 'PASS'
                    )
                ]) {

                    sh '''
                    echo $PASS | docker login \
                    -u $USER \
                    --password-stdin

                    docker push $IMAGE:$TAG
                    '''
                }
            }
        }

        stage('Deploy Swarm') {
            steps {
                sshagent(credentials: ['vagrant']) {
                    sh '''
                    ssh \
                    -p 2222 \
                    -o StrictHostKeyChecking=no \
                    vagrant@127.0.0.1 \
                    "docker service update --image $IMAGE:$TAG react-frontend"
                    '''
                }
            }
        }
    }
}
