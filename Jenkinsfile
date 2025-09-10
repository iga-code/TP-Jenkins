pipeline {
  agent any
  stages {
    stage('stage1') {
      parallel {
        stage('stage1') {
          steps {
            sh 'grep user /etc/user'
          }
        }

        stage('stage2') {
          steps {
            sh '''if test `grep -c user /etc/passwd` -ne 0
then 
find / -user user  > /tmp/user
fi'''
          }
        }

        stage('stage3') {
          steps {
            sh '''for i in `cat /tmp/user`
do
ls -il $i
done'''
          }
        }

      }
    }

  }
}