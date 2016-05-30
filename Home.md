### May 30 2016
To get mvn package to build the uber jar, I added a section in pom.xml plugins - first is the one to build, the second, shade, is the one to do an uber jar I believe.

to use log4j RollingFileAppender (switches to using new file name based on date/time) must add apache log4j extras to the pom file.  Also, to use SLF4J must add slf4j-api and log4j to pom file AND must add slf4j-log4j12-VERSION.jar to classpath in the java command that runs the app on the server host.  Also, see log4j.properties for a real example of using date in file name, and printing to file AND standard out. You can define your own name of the appender - I've used 'stdout' and 'rollingAppender' but any string will do I think.

Pretty good log4j tutorial : http://www.tutorialspoint.com/log4j/log4j_logging_files.htm

### May 25 2016
“Invalid signature file” error when trying to run a jar : http://stackoverflow.com/a/6743609

Running linux server on port 80 : http://serverfault.com/questions/112795/how-can-i-run-a-server-on-linux-on-port-80-as-a-normal-user
### May 24 2016

To expose a web server, make sure to add the port your app is listening to to the security group rules - just add HTTP for general web calls, and add custom TCP rule for any random port, and put 0.0.0.0/0 as port.

solano deployment - https://ci.solanolabs.com/#
codepipeline - https://console.aws.amazon.com/codepipeline/home?region=us-east-1#/view/masudio-site-pipeline
codedeploy - https://console.aws.amazon.com/codedeploy/home?region=us-east-1#/deployments/d-DQ18XUMYF

need to configure codedeploy
### May 23 2016

uninstall java 7 and install java 8 on aws ec2 host:
http://serverfault.com/a/664651

ssh to pem file protected ec2 host: http://stackoverflow.com/a/8195656