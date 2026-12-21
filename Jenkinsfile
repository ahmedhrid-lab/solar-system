pipeline{
    agent any
    tools {
        nodejs 'nodejs-26.15.1'
    }
    stages{
        stage("A"){
            steps{
                echo "========executing A========"
                sh '''
                    node -v
                    npm -v
                '''
            }
            
        }
    }
    
}