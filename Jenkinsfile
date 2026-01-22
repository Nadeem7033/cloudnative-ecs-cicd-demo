pipeline {
  agent any

  stages {
    stage('Deploy to ECS') {
      steps {
        sh '''
          aws ecs update-service \
            --cluster cloudnative-fargate-cluster \
            --service cloudnative-service \
            --force-new-deployment
        '''
      }
    }
  }
}
