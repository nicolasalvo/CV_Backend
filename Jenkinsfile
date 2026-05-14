pipeline {
    agent any
    stages {
        stage('Validar Sintaxis PHP') {
            steps {
                sh 'php -l index.php'
            }
        }
        stage('Desplegar a Apache') {
            steps {
                // Copia el archivo a la ruta de Apache de tu CV
                sh 'sudo cp index.php /var/www/html/cv_site/'
                sh 'sudo systemctl reload apache2'
            }
        }
    }
}
