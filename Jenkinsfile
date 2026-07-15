pipeline {
    agent any

    environment {
        AWS_REGION        = 'us-east-1'
        AWS_ACCOUNT_ID    = '371590514646'
        ECR_REGISTRY      = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        ECR_REPOSITORY    = 'schoolapp'

        EKS_CLUSTER_NAME  = 'schoolapp-eks'

        HELM_RELEASE_NAME = 'schoolapp'
        HELM_NAMESPACE    = 'schoolapp'

        APP_REPO          = 'https://github.com/Prenay123/dotnet-application.git'
        HELM_REPO         = 'https://github.com/Prenay123/helm-DotnetApplication.git'
    }

    stages {

        stage('Checkout') {
            steps {

                dir('app') {
                    git branch: 'main', url: APP_REPO
                }

                dir('helm') {
                    git branch: 'main', url: HELM_REPO
                }
            }
        }

        stage('Verify Workspace') {
            steps {

                sh '''
                    echo "===== Workspace ====="
                    pwd
                    ls -la

                    echo ""
                    echo "===== APP ====="
                    ls -la app

                    echo ""
                    echo "===== HELM ====="
                    ls -la helm

                    echo ""
                    echo "===== Helm Chart ====="
                    find helm -maxdepth 2
                '''
            }
        }

        stage('Docker Build') {
            steps {

                dir('app') {

                    echo "Building Docker Image..."

                    sh """
                        docker build \
                          -t ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER} \
                          -t ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest \
                          .
                    """
                }
            }
        }

        stage('Login to Amazon ECR') {
            steps {

                echo "Logging into Amazon ECR..."

                sh """
                    aws ecr get-login-password --region ${AWS_REGION} \
                    | docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}
                """
            }
        }

        stage('Push Image') {
            steps {

                echo "Pushing Docker Images..."

                sh "docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER}"

                sh "docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:latest"
            }
        }

        stage('Configure kubectl') {
            steps {

                echo "Updating kubeconfig..."

                sh """
                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER_NAME}
                """

                sh "kubectl get nodes"
            }
        }

        stage('Helm Deploy') {
            steps {

                dir('helm') {

                    echo "Deploying with Helm..."

                    sh '''
                        echo "Current Directory:"
                        pwd

                        echo ""
                        echo "Contents:"
                        ls -la
                    '''

                    sh """
                        helm upgrade --install ${HELM_RELEASE_NAME} . \
                          --namespace ${HELM_NAMESPACE} \
                          --create-namespace \
                          --set image.repository=${ECR_REGISTRY}/${ECR_REPOSITORY} \
                          --set image.tag=${BUILD_NUMBER} \
                          --set serviceAccount.irsaRoleArn=arn:aws:iam::${AWS_ACCOUNT_ID}:role/external-secrets-role
                    """
                }
            }
        }
    }

    post {

        success {
            echo "Deployment completed successfully."
        }

        failure {
            echo "Deployment failed."
        }
    }
}