pipeline {
   agent {
        label 'windows-agentvm'
    }

   options {
        skipDefaultCheckout(true)
    }
  stages {

   stage('Check Git') {
    steps {
        bat 'git --version'
        bat 'where git'
    }
      
   }
   
   stage('Clone Project') {
            steps {
                deleteDir()
                bat 'git clone -b master https://github.com/Meenakshiii-bit/Amazon-Ecom.git .'
     }
      
   }
   stage('clean') {
      steps {
           bat 'mvn clean'
       }
   }

   stage('compile') {
      steps {
           bat 'mvn compile'
       }
   }

   stage('test') {
      steps {
           bat 'mvn test'
       }
   }

   stage('build') {
      steps {
           bat 'mvn clean install'
       }
   }
   
}

}
