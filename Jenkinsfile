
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
      securityContext:
        privileged: true
      env:
        - name: DOCKER_TLS_CERTDIR
          value: ""
      command: ["dockerd"]
      args:
        - "--host=tcp://0.0.0.0:2375"
        - "--host=unix:///var/run/docker.sock"
      readinessProbe:
        tcpSocket:
          port: 2375
        initialDelaySeconds: 5
        periodSeconds: 5
      volumeMounts:
        - name: registry-config
          mountPath: /registry-auth
          readOnly: true

  volumes:
    - name: registry-config
      secret:
        secretName: artifact-registry-docker-config
'''
        }
    }

    environment {
        PROJECT_ID = 'qwiklabs-gcp-02-6ed95292229b'
        REGION = 'us-central1'
        IMAGE = "us-central1-docker.pkg.dev/qwiklabs-gcp-02-6ed95292229b/web-app/python-app:${BUILD_NUMBER}"
        DOCKER_HOST = 'tcp://localhost:2375'
        DOCKER_TLS_CERTDIR = ''
        DOCKER_CONFIG = '/tmp/docker-config'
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
                    sh '''
                        python -m pip install --no-cache-dir -r requirements.txt
                    '''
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

        stage('Configure Docker Authentication') {
            steps {
                container('docker') {
                    sh '''
                        mkdir -p "${DOCKER_CONFIG}"

                        cp /registry-auth/config.json \
                           "${DOCKER_CONFIG}/config.json"

                        chmod 700 "${DOCKER_CONFIG}"
                        chmod 600 "${DOCKER_CONFIG}/config.json"
                    '''
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                container('docker') {
                    sh '''
                        docker version

                        docker build \
                          -t "${IMAGE}" \
                          .
                    '''
                }
            }
        }

        stage('Push to Artifact Registry') {
            steps {
                container('docker') {
                    sh '''
                        docker push "${IMAGE}"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Image pushed: ${IMAGE}"
        }

        failure {
            echo 'Pipeline failed. Check the stage console output.'
        }
    }
}

