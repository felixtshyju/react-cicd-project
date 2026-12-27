pipeline {
  agent any
  environment {
    IMAGE = 'felixtshyju/react-app'
    TAG   = "${BUILD_NUMBER}"
  }
  stages {
    stage('Clean Workspace')        { steps { deleteDir() } }
    stage('Checkout Source Code')   { steps { checkout scm } }
    stage('Install Dependencies')   { steps { sh 'npm ci' } }
    stage('Unit Testing')           { steps { sh 'npm test' } }
    stage('Build React Application'){ steps { sh 'npm run build' } }
    stage('SonarQube Code Scan') {
      steps {
        withSonarQubeEnv('sonarqube') {
          sh "${tool 'sonar-scanner'}/bin/sonar-scanner"
        }
      }
    }
    stage('Quality Gate') {
      steps { timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } }
    }
    stage('Docker Build') {
      steps { sh 'docker build -t $IMAGE:$TAG -t $IMAGE:latest .' }
    }
    stage('Trivy Image Scan') {
      steps { sh 'trivy image --severity HIGH,CRITICAL --exit-code 0 --no-progress $IMAGE:$TAG' }
    }
    stage('Docker Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$TAG'
          sh 'docker push $IMAGE:latest'
        }
      }
    }
    stage('Configure AWS CLI')      { steps { sh 'aws --version' } }
    stage('Connect to Kubernetes')  { steps { sh 'kubectl cluster-info' } }
    stage('Deploy using Manifests') {
      steps {
        sh 'kubectl apply -f k8s/'
        sh 'kubectl set image deployment/react-app react-app=$IMAGE:$TAG'
      }
    }
    stage('Verify Rollout')         { steps { sh 'kubectl rollout status deployment/react-app --timeout=120s' } }
    stage('Health Check')           { steps { sh 'sleep 5 && curl -f http://localhost:30080' } }
  }
  post {
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
