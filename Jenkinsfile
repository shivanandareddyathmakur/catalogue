@Library('jenkins-shared-library') _

def configMap = [
    project: "roboshop",
    component: "catalogue"
]

//if branch is not equal to main, then run CI pipelines
if ( ! env.BRANCH_NAME.equalsIgnoreCase('main') ){
    nodejsEKSpipeline.groovy(configMap)
}
else{
    echo "please follow the CR process"
}