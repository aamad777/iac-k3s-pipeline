pipeline {
  agent {
    kubernetes {
      label 'deploy-all-apps'
      defaultContainer 'tools'
      yaml """
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins-deployer
  containers:
  - name: tools
    image: python:3.12-bookworm
    command: ["cat"]
    tty: true
    volumeMounts:
    - name: bigdisk
      mountPath: /mnt/bigdisk
  volumes:
  - name: bigdisk
    hostPath:
      path: /mnt/bigdisk
"""
    }
  }

  stages {
    stage('Sanity check') {
      steps {
        sh '''
          set -e
          ls -ld /mnt/bigdisk
          ls -ld /mnt/bigdisk/iac-k3s
          python3 --version
        '''
      }
    }

    stage('Build + Push ALL') {
      steps {
        sh '''
          set -e
          cd /mnt/bigdisk/iac-k3s
          apt-get update -y
          apt-get install -y git
          python3 -m pip install --no-cache-dir pyyaml
          chmod +x build_all.sh deploy_all.sh
          ./build_all.sh
        '''
      }
    }

    stage('Deploy ALL to k3s') {
      steps {
        sh '''
          set -e
          cd /mnt/bigdisk/iac-k3s
          ./deploy_all.sh
        '''
      }
    }
  }
}
