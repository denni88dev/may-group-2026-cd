#node --> please run everything on my pipiline
#creating docker pod and running agent pod inside of it

template = '''
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: kubernetes
  name: kubernetes
spec:
  serviceAccountName: kubernetes
  containers:
  - image: kaizenacademy/my-binary:1.0.0
    name: kubernetes
    '''

podTemplate(cloud: 'kubernetes', label: 'kubernetes', name: 'kubernetes', yaml: template) {
    node("kubernetes") {             #-> specifying wich pod (kubernetes pod) to use  
        container("kubernetes") {    #-> please use container(template) with "docker" label
        stage ("Checkout SCM") {     #-> naming
            git branch: 'main', url: 'https://github.com/denni88dev/may-group-2026-cd.git'   # should print the hostname, runner
        }
        stage ('Deploy') {
            sh "helm upgrade --install flask ./flask-app --set deployment.image=denni88dev/jenkins-flask-app"
        }
        
}
}
}




