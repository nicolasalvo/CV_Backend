pipeline {
    agent any
    stages {
        stage('Desplegar CV') {
            steps {
                sh 'cp index.php /var/www/html/cv_site/'
                echo '¡CV desplegado correctamente en Apache!'
            }
        }
    }
}
