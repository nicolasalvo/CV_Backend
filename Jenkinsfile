pipeline {
    agent any
    stages {
        stage('Desplegar CV') {
            steps {
                sh 'mkdir -p userContent/cv'
                sh 'cp index.php userContent/cv/'
                echo '¡CV desplegado con éxito en el almacenamiento público de Jenkins!'
            }
        }
    }
}
