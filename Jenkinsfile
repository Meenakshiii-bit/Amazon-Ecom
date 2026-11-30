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
   
   stage('clone project') {
      steps {
           git branch:'master' , url:'https://github.com/Meenakshiii-bit/Amazon-Ecom.git'
       }
   }

   stage('clean') {
      steps {
           sh 'mvn clean'
       }
   }

   stage('compile') {
      steps {
           sh 'mvn compile'
       }
   }

   stage('test') {
      steps {
           sh 'mvn test'
       }
   }

   stage('build') {
      steps {
           sh 'mvn clean install'
       }
   }
   
}

}
