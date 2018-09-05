# Introduction.

Sometimes it is needed to control access to multiple services exposed through multiple ports via a single server. As a example consider a situation where Kibana is exposed through port 8000 and Cerebro (monitoring agent for Elastic search cluster) is exposed through port 8100 to the outside world. Consider that Kibana is using its default port as 5601 and Cerebro using port 9000 as its default port. We need to block these default ports and only allow the access to these services via port 8000 and 8100 with authentication. The basic solution we can use is by configuring a web server to expose and control these services. Nginx is a very easy to configure web server which we can use to achieve these goals. SSL with http authentication is a security mechanism which we can utilized to control the access to the services.

## As the first step need to install NGINX on Centos 7.

