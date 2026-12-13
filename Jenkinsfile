node {
    stage('Preparation') {
        catchError(buildResult: 'SUCCESS') {
            sh 'docker stop samplerunning'
            sh 'docker rm samplerunning'
        }
    }
    stage('Build') {
        build 'BuildSampleApp'
    }
    stage('Results') {
        build 'TestSampleApp'
    }
    stage('Production') {
        checkout scm
        withEnv(['DOCKER_HOST=ssh://vagrant@192.0.2.10']) {
            sh 'docker rm -f samplerunning || true'
            sh 'bash ./sample-app.sh'
        }
    }
}