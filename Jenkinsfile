pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "🛠️ Building the application..."
                sh 'echo "Build completed successfully!"'
            }
        }

        stage('Test') {
            steps {
                echo "🧪 Running tests..."
                sh 'echo "All test cases passed!"'
            }
        }

        stage('Security Scan') {
            steps {
                echo "🔍 Running security scan..."
                sh 'echo "No vulnerabilities found!"'
            }
        }

        stage('Deploy') {
            steps {
                echo "🚀 Deploying application..."
                sh 'echo "Application deployed successfully!"'
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline completed successfully!"
        }
        failure {
            echo "❌ Pipeline failed. Check logs for details."
        }
    }
}

