pipeline {
    agent {
        kubernetes {
            defaultContainer 'python'
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: python
    image: python:3.12-slim
    command: ["cat"]
    tty: true
  - name: docker
    image: docker:27-dind
    command: ["dockerd"]
    args:
      - "--host=tcp://0.0.0.0:2375"
      - "--host=unix:///var/run/docker.sock"
    securityContext:
      privileged: true
    env:
      - name: DOCKER_TLS_CERTDIR
        value: ""
    readinessProbe:
      tcpSocket:
        port: 2375
      initialDelaySeconds: 5
      periodSeconds: 5
    volumeMounts:
      - name: registry-config
        mountPath: /root/.docker/config.json
        subPath: config.json
        readOnly: true
  volumes:
  - name: registry-config
    secret:
      secretName: artifact-registry-docker-config
      items:
        - key: .dockerconfigjson
          path: config.json
'''
        }
    }

    environment {
        IMAGE = "us-east1-docker.pkg.dev/qwiklabs-gcp-04-a0342c43e833/web-app/python-app:${BUILD_NUMBER}"
        DOCKER_HOST = 'tcp://localhost:2375'
        DOCKER_TLS_CERTDIR = ''
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                container('python') {
                    sh 'python -m pip install --no-cache-dir -r requirements.txt'
                }
            }
        }

        stage('Unit Tests') {
            steps {
                container('python') {
                    sh 'python -m pytest -v'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                container('docker') {
                    sh 'docker build -t ${IMAGE} .'
                }
            }
        }

        stage('Push to Artifact Registry') {
            steps {
                container('docker') {
                    sh 'docker push ${IMAGE}'
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Image pushed to ${IMAGE}"
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
