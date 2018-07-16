* docker container run -d -p 3316:3316 --name mysqldb -e MYSQL_RANDOM_ROOT_PASSWORD=yes mysql  --> MYSQL
* docker container run -d -p 8080:80 --name webserver httpd --> APACHE WEB SERVER
* docker container run -d -p 80:80 --name proxy nginx --> 
* docker container run -it --name proxy nginx bash --> 
* docker container exec -it mysqldb bash
* docker container inspect --format '{{ .NetworkSettings.IPAddress }}' webhost
* docker container run -d  --name new_nginx --network my_app_net nginx
* docker network inspect my_app_network
