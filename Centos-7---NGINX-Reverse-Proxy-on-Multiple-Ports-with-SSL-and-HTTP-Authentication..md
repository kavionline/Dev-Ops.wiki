# Introduction.

Sometimes it is needed to control access to multiple services exposed through multiple ports via a single server. As a example consider a situation where Kibana is exposed through port 8000 and Cerebro (monitoring agent for Elastic search cluster) is exposed through port 8100 to the outside world. Consider that Kibana is using its default port as 5601 and Cerebro using port 9000 as its default port. We need to block these default ports and only allow the access to these services via port 8000 and 8100 with authentication. The basic solution we can use is by configuring a web server to expose and control these services. Nginx is a very easy to configure web server which we can use to achieve these goals. SSL with http authentication is a security mechanism which we can utilized to control the access to the services.

### 1.Install NGINX on Centos 7.

Execute flowing commands in terminal with a sudo user. 
```
sudo yum -y install epel-release
sudo yum -y install nginx httpd-tools
```
### 2.Configure NGINX to use reverse proxy for Kibana (8000).

Once the nginx is installed we can configure it to block all incoming requests to the server except only to the allowed ports. 
Now open the Nginx configuration file in your favorite editor. We will use vim
```
sudo vim /etc/nginx/nginx.conf
```

Find the default server block (starts with server {), the last configuration block in the file, and delete it. 
When you are done, the last two lines in the file should look like this
```
	include /etc/nginx/conf.d/*.conf;
}
```
Save and exit.

Now we will create an Nginx server block in a new file
```
sudo vim /etc/nginx/conf.d/kibana.conf
```
Assume that the kibana runs on the same server on port 5601 where nginx is installed.
Paste the following code block into the file. Be sure to update the server_name to match your server's name:
```
server {
        listen 8000;

    	server_name example.com;

    	auth_basic "Restricted Access";
    	auth_basic_user_file /etc/nginx/htpasswd.users;

    	location / {
        	proxy_pass http://localhost:5601;
        	proxy_http_version 1.1;
        	proxy_set_header Upgrade $http_upgrade;
        	proxy_set_header Connection 'upgrade';
       		proxy_set_header Host $host;
        	proxy_cache_bypass $http_upgrade;        
    	}
}
```
Save and exit.

Now start and enable Nginx to put our changes into effect
```
sudo systemctl start nginx
sudo systemctl enable nginx
```






