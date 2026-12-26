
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

    - name: kaniko
      image: gcr.io/kaniko-project/executor:v1.23.2-debug
      command: ["/busybox/cat"]
      tty: true
'''
        }
    }

    environment {
        IMAGE = "us-central1-docker.pkg.dev/qwiklabs-gcp-02-6ed95292229b/web-app/python-app:${BUILD_NUMBER}"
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

        stage('Build and Push Image') {
            steps {
                container('kaniko') {
                    sh '''
                        mkdir -p /kaniko/.docker

                        cat > /kaniko/.docker/config.json <<'EOF'
{
  "credHelpers": {
    "us-central1-docker.pkg.dev": "gcr"
  }
}
EOF

                        /kaniko/executor \
                          --context="${WORKSPACE}" \
                          --dockerfile="${WORKSPACE}/Dockerfile" \
                          --destination="${IMAGE}"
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
            echo 'FAILED: Check the stage logs.'
        }
    }
}

