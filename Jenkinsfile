pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Backend Build') {
            steps {
                sh '''
                    cd backend
                    chmod +x mvnw
                    ./mvnw clean package -DskipTests
                '''
            }
        }

        stage('Frontend Build') {
            steps {
                sh '''
                    cd frontend
                    npm install
                    npm run build
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t employee-backend:1.0 ./backend
                    docker build -t employee-frontend:1.0 ./frontend
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop employee-backend || true
                    docker rm employee-backend || true

                    docker stop employee-frontend || true
                    docker rm employee-frontend || true

                    docker run -d \
                      --name employee-backend \
                      --network employee-management-ci-cdfile_employee-network \
                      -p 8081:8081 \
                      -e SPRING_DATASOURCE_URL="jdbc:mysql://employee-mysql:3306/employee_db" \
                      -e SPRING_DATASOURCE_USERNAME="employee" \
                      -e SPRING_DATASOURCE_PASSWORD="employee123" \
                      employee-backend:1.0

                    docker run -d \
                      --name employee-frontend \
                      -p 80:80 \
                      employee-frontend:1.0
                '''
            }
        }
    }
}
