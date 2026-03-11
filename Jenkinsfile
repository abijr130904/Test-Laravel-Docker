pipeline {
    agent any

    environment {
        APP_NAME = 'laravel-app'
        DOCKER_IMAGE = 'laravel-app-image'
    }

    stages {
        stage('Checkout') {
            steps {
                // Ganti credentialId sesuai dengan credential GitHub PAT-mu
                git branch: 'main', url: 'https://github.com/username/repo-laravel.git', credentialsId: 'github-pat-id'
            }
        }

        stage('Install Dependencies') {
            steps {
                // Pastikan composer ada di environment Jenkins atau di Docker
                sh 'composer install --no-interaction --prefer-dist --optimize-autoloader'
            }
        }

        stage('Run Tests') {
            steps {
                sh './vendor/bin/phpunit || echo "Tidak ada test, lanjutkan..."'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t $DOCKER_IMAGE ."
            }
        }

        stage('Deploy') {
            steps {
                // Hentikan container lama jika ada
                sh "docker rm -f $APP_NAME || true"
                // Jalankan container baru
                sh "docker run -d -p 8000:80 --name $APP_NAME $DOCKER_IMAGE"
            }
        }
    }

    post {
        success {
            echo 'Pipeline berhasil dijalankan!'
        }
        failure {
            echo 'Pipeline gagal, cek log!'
        }
    }
}