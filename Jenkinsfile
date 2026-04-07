pipeline
{
  agent any

  tools
  {
    maven "mymaven"
  }

  stages
  {
    stage('clone Repo')
    {
      steps
      {
        git "https://github.com/HemantKr27/DevOpsCodeDemo.git"  
      }
    }

    stage('Compile Code')
    {
      steps
      {
        sh "mvn compile"
      }
    }

    stage('Test Code')
    {
      steps
      {
        sh "mvn test"
      }
    }

    stage('Build Code')
    {
      steps
      {
        sh "mvn package"
      }
    }

    stage('Deploy App')
    {
      steps
      {
        deploy adapters: [tomcat9(credentialsId: 'tomcatcredentials', path: '', url: 'http://16.16.149.149:8080/')], contextPath: null, war: '**/*.war'
      }
    }
  }
}
