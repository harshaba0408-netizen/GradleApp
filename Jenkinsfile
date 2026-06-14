pipeline{
agent any
tools{
gradle 'Gradle'
jdk 'JDK'
}
stages{
stage('Checkout'){
steps{
git branch: 'main',
url: 'https://github.com/harshaba0408-netizen/GradleApp.git'
}}
stage('Build'){
steps{
sh 'gradle clean build'
}}
stage('Test'){
steps{
sh 'gradle test'
}}
stage('Run application'){
steps{
sh 'gradle run'
}}}
post{
success{
echo 'Build successful'
}
failure{
echo 'Build failure'
}}}
