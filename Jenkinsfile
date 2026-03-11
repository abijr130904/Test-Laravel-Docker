node {

    checkout scm

    stage("Install Dependency") {
        docker.image('composer:2').inside('-u root') {
            sh '''
            git config --global --add safe.directory /var/jenkins_home/workspace/PSM-DevOps-1
            composer install --ignore-platform-req=ext-intl
            '''
        }
    }

    stage("Testing") {
        docker.image('ubuntu').inside('-u root') {
            sh 'echo "Pipeline workshop berhasil dijalankan"'
        }
    }

}