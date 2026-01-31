pipeline {
    agent any

    options {
        disableConcurrentBuilds
    }

    environment{
        IMAGE_NAME ="mayuridp/multibranch-flask-app"
        GIT_USER = "MayuDPatil"
        GIT_EMAIL = "mayupatil313918@gmail.com"

        stages {
            stage ("Checkout"){
                steps {
                    checkout scm
                }
            }
            stage()"Build and push iamge" ){
                when {branch "main"}
                steps{
                    def IMAGE_TAG = "build-${BUILD_NUMBER}"
                    withCredentials([string(             credentialsId: 'docker' ,variable:'DOCKER_TOKEN')])
                    {
                        sh """
                        docker login -u myuridp -p $DOCKER_TOKEN
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        """
                    }
                    env.IMAGE_TAG = IMAGE_TAG
                    }
                }
            }
            stage("Update k8s manifest"){
                when {branch 'main'}
                steps{
                    scripts {
                        withCredentials([string(
                            credentialsId: github
                            variable: "GITHUB_TOKEN"
                        )]){
                            sh """
                            set -e 
                            git config user.name "$GIT_USER"
                            git config user.email "$GIT_EMAIL"
                            git fetch origin
                            git checkout main
                            git reset --hard origin/main
                            sed -i 's|image:.*|image:${IMAGE_NAME}:${IMAGE_TAG}|' k8s/deployment.yaml
                            git add k8s/deploument.yaml
                            git diff --cached --quite || git commit -m "Updated image to  ${IMAGE_TAG}"
                            git push https://${GIT_USERNAME}:${GIT_TOKEN}@github.com/MayuDPatil/production-deployment-kastro.git main
                            """
                        }
                    }
                }
            }
            stage()
        }
    }
}