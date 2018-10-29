AWS EC2 사용해보기(jenkins용) //참고 url : https://medium.com/@mohan08p/install-and-configure-jenkins-on-amazon-ami-8617f0816444

1. ec2 생성
aws 로그인 -> ec2 -> 새 인스턴스 생성 -> 키 생성(pem) -> 보안그룹 설정

2. putty 연동
putty 설치 -> key generate[load -> save public key] -> 연동(id:ec2-user) public dns name 

3. jenkins 설치 
Installing Jenkins
- Before we do anything, we’re going to check that our operating system is up to date and install any outdated packages.[update 설정]
sudo yum -y update

- Jenkins requires Java 1.8. However, Amazon Linux comes preinstalled with Java 1.7. Let’s replace 1.7 with 1.8. We’re going to install Java 1.8 first to prevent any of our AWS CLI tools from being uninstalled due to the Java dependancy breaking.[JAVA 1.8 설치]
sudo yum install java-1.8.0
sudo yum remove java-1.7.0-openjdk

- We need to add the Jenkins repository so that yum knows where to install Jenkins from.[repository 경로 설정]
sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo

- Next, we’re adding the Jenkins GPG key to our trusted keys so that we’re able to install Jenkins, verifying that the files are being sourced from a trusted location.[import key]
sudo rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key

- Great! We’ve prepared our environment with the required dependancies so we can now install Jenkins.[install]
sudo yum install jenkins

- Let’s start the Jenkins service:[start]
sudo service jenkins start
sudo service jenkins restart
sudo service jenkins stop

- If you want Jenkins to automatically start when your instance is started, we can use chkconfig to add Jenkins to our startup services.[자동시작 설정]
sudo chkconfig --add jenkins

/etc/sysconfig/jenkins (config 내용 - 포트변경)
 sudo cat /var/lib/jenkins/secrets/initialAdminPassword (unlock용)