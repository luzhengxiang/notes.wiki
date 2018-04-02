挂载目录启动
docker run -it -d --privileged=true  -p 8080:80 -v /D/test/:/usr/local/tomcat/webapp 11df4b40749f


启动mysql 设置用户名密码
docker run  -e MYSQL_ROOT_PASSWORD=123456 --name root  -p 3306:13306 -d mysql