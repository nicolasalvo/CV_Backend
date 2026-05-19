pipeline {
    agent any
    stages {
        stage('Desplegar CV') {
            steps {
                sh 'mkdir -p /var/www/html/cv_site'
                sh 'cp index.php /var/www/html/cv_site/'
                echo '¡CV desplegado con éxito en Apache!'
            }
        }
    }
}
