pipeline {
  agent any
  environment {
    DOCKER_IMAGE = 'mohamedalitoufahi/mon-app'
    TAG = "${env.BUILD_NUMBER ?: 'local'}"
  }
  stages {
    stage('Cloner le dépôt') {
      steps {
        checkout scm
      }
    }
    stage('Build app') {
      steps {
        pipeline {
          agent any

          parameters {
            booleanParam(name: 'USE_MINIKUBE', defaultValue: true, description: 'Si true: charge l\'image dans Minikube (minikube image load). Sinon: pousse sur le registry configuré')
            string(name: 'DOCKER_REPO', defaultValue: 'votre-dockerhub/mon-app', description: 'Repository Docker (ex: monhubuser/mon-app)')
          }

          environment {
            TAG = "${env.BUILD_NUMBER ?: 'local'}"
          }

          stages {
            stage('Checkout') {
              steps { checkout scm }
            }

            stage('Install dependencies') {
              steps {
                dir('app') { sh 'npm ci' }
              }
            }

            stage('Build Docker image') {
              steps {
                sh "docker build -t ${params.DOCKER_REPO}:${TAG} app/"
              }
            }

            stage('Load or Push image') {
              steps {
                script {
                  if (params.USE_MINIKUBE.toBoolean()) {
                    echo "Using Minikube: loading image ${params.DOCKER_REPO}:${TAG} into Minikube"
                    // Requires minikube binary available on the agent
                    sh "minikube image load ${params.DOCKER_REPO}:${TAG} || true"
                  } else {
                    echo "Pushing image to Docker registry: ${params.DOCKER_REPO}:${TAG}"
                      sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                      sh "docker push ${params.DOCKER_REPO}:${TAG}"
                    }
                  }
                }
              }
            }

            stage('Deploy (kubectl, manifests)') {
              steps {
                script {
                  // Try to use kubeconfig credential if present, otherwise rely on agent kube context
                  try {
                    withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                      sh "kubectl --kubeconfig $KUBECONFIG set image deployment/mon-app-deployment mon-app=${params.DOCKER_REPO}:${TAG} --namespace=default || true"
                      sh "kubectl --kubeconfig $KUBECONFIG apply -f deployment.yaml"
                      sh "kubectl --kubeconfig $KUBECONFIG apply -f service.yaml"
                    }
                  } catch (e) {
                    echo "kubeconfig credential not found or failed — using default kubectl context on the agent"
                    sh "kubectl set image deployment/mon-app-deployment mon-app=${params.DOCKER_REPO}:${TAG} --namespace=default || true"
                    sh "kubectl apply -f deployment.yaml"
                    sh "kubectl apply -f service.yaml"
                  }
                }
              }
            }
          }

          post {
            success { echo "Pipeline terminé avec succès. Image: ${params.DOCKER_REPO}:${TAG}" }
            failure { echo 'Pipeline échoué.' }
          }
        }
