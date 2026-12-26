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
        IMAGE_TAGGED = "us-east1-docker.pkg.dev/qwiklabs-gcp-04-a0342c43e833/web-app/python-app:${BUILD_NUMBER}"
        IMAGE_LATEST = "us-east1-docker.pkg.dev/qwiklabs-gcp-04-a0342c43e833/web-app/python-app:latest"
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
                    sh 'python -m pip install --no-cache-dir -r requirements.txt pip-audit bandit'
                }
            }
        }

        stage('SCA - Dependency Scan') {
            steps {
                container('python') {
                    sh 'pip-audit -r requirements.txt --desc || true'
                }
            }
        }

        stage('SAST - Static Code Scan') {
            steps {
                container('python') {
                    sh 'bandit -r . -x ./.git --severity-level medium || true'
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
                    sh 'docker build -t ${IMAGE_TAGGED} .'
                }
            }
        }

        stage('DAST - Dynamic Container Check') {
            steps {
                container('docker') {
                    sh '''
                      set -e
                      APP_PORT=8080
                      docker run -d --name dast-target -p ${APP_PORT}:${APP_PORT} ${IMAGE_TAGGED}
                      trap 'docker rm -f dast-target >/dev/null 2>&1 || true' EXIT
                      sleep 3
                      curl -i -sS http://localhost:${APP_PORT}/ | head -n 25
                    '''
                }
            }
        }

        stage('Push to Artifact Registry') {
            steps {
                container('docker') {
                    sh '''
                      docker tag ${IMAGE_TAGGED} ${IMAGE_LATEST}
                      docker push ${IMAGE_TAGGED}
                      docker push ${IMAGE_LATEST}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Pushed ${IMAGE_TAGGED} and ${IMAGE_LATEST}"
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
