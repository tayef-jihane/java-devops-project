pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 35, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '8'))
    }
    triggers { githubPush() }
    environment {
        EC2 = '16.192.187.149'
        SONAR_HOST_URL = 'http://sonar:9000'
        MAVEN_OPTS = '-Xmx512m'
    }
    stages {
        stage('GitHub') {
            steps {
                deleteDir()
                checkout scm
                script {
                    env.REVISION = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
                    withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                        env.IMAGE = env.DH_USER + '/java-devops:' + env.REVISION + '-' + env.BUILD_NUMBER
                    }
                }
            }
        }
        stage('Compilation') {
            steps { sh 'mvn -B -ntp clean compile' }
        }
        stage('JUnit et Mockito') {
            steps { sh 'mvn -B -ntp test' }
            post { always { junit 'target/surefire-reports/TEST-*.xml' } }
        }
        stage('JaCoCo et JAR') {
            steps {
                sh 'mvn -B -ntp -DskipTests verify && test -s target/site/jacoco/jacoco.xml'
                archiveArtifacts artifacts: 'target/site/jacoco/**'
            }
        }
        stage('SonarQube et Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        set +x
                        set --
                        while IFS= read -r prop; do set -- "$@" "-D$prop"; done < sonar-project.properties
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar "$@"
                    '''
                }
            }
        }
        stage('Docker build') {
            steps { sh 'docker build --pull -f docker/Dockerfile -t "$IMAGE" .' }
        }
        stage('Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        set +x
                        export DOCKER_CONFIG=$(mktemp -d)
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT
                        printf '%s' "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push "$IMAGE" >push.log
                        cat push.log
                        sed -n 's/.*digest: \\(sha256:[0-9a-f]*\\).*/\\1/p' push.log | tail -1 >digest
                        grep -Ex 'sha256:[0-9a-f]{64}' digest
                    '''
                }
                archiveArtifacts artifacts: 'digest'
            }
        }
        stage('K3s, rollout et tests HTTP') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ci', keyFileVariable: 'KEY', usernameVariable: 'LOGIN'),
                                 file(credentialsId: 'ec2-hosts', variable: 'HOSTS')]) {
                    sh '''
                        ssh -i "$KEY" -o BatchMode=yes -o IdentitiesOnly=yes -o ConnectTimeout=15 -o StrictHostKeyChecking=yes -o UserKnownHostsFile="$HOSTS" "$LOGIN@$EC2" "$(cat digest)"
                    '''
                }
            }
        }
    }
    post {
        always {
            sh 'if [ -n "$IMAGE" ]; then docker image rm "$IMAGE" || true; fi'
            deleteDir()
        }
    }
}
// Restore original Jenkinsfile version