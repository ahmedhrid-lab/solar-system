pipeline{
    agent any
    tools {
        nodejs 'nodejs-26.15.1'
    }
    stages{
        stage("Install Deps"){
            steps{
                echo "========executing Install Deps========"
                sh 'npm install --no-audit '
            }
            
        }
    }
    
}