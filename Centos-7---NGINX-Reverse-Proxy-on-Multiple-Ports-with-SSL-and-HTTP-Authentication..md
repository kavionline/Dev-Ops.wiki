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

Use htpasswd to create an admin user, called "kibanaadmin" (you should use another name), that can access the Kibana web interface
```
sudo htpasswd -c /etc/nginx/kibana.users kibanaadmin
```
Enter a password at the prompt. Remember this login, as you will need it to access the  Kibana web interface.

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
    	auth_basic_user_file /etc/nginx/kibana.users;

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

### 3.Verify if the reverse proxy is working.

Try to access the server via a browser <server_ip>:8000 and you should be prompted with a login screen to authenticate using the username and the password used above.

### 4.Enabling SSL.
We need to add the SSL capability to provide more security to the service. TLS/SSL works by using a combination of a public certificate and a private key. The SSL key is kept secret on the server. It is used to encrypt content sent to clients. The SSL certificate is publicly shared with anyone requesting the content. It can be used to decrypt the content signed by the associated SSL key.

The /etc/ssl/certs directory, which can be used to hold the public certificate, should already exist on the server. Let's create an /etc/ssl/private directory as well, to hold the private key file. Since the secrecy of this key is essential for security, we will lock down the permissions to prevent unauthorized access:

#### 4.1 Create the SSL Certificate.
```
sudo mkdir /etc/ssl/private
sudo chmod 700 /etc/ssl/private
```
Now, we can create a self-signed key and certificate pair with OpenSSL in a single command by typing:
```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt
```

You will be asked a series of questions. Before we go over that, let's take a look at what is happening in the command we are issuing:

* openssl: This is the basic command line tool for creating and managing OpenSSL certificates, keys, and other files.
* req: This subcommand specifies that we want to use X.509 certificate signing request (CSR) management. The "X.509" is a public key infrastructure standard that SSL and TLS adheres to for its key and certificate management. We want to create a new X.509 cert, so we are using this subcommand.
* -x509: This further modifies the previous subcommand by telling the utility that we want to make a self-signed certificate instead of generating a certificate signing request, as would normally happen.
* -nodes: This tells OpenSSL to skip the option to secure our certificate with a passphrase. We need Nginx to be able to read the file, without user intervention, when the server starts up. A passphrase would prevent this from happening because we would have to enter it after every restart.
* -days 365: This option sets the length of time that the certificate will be considered valid. We set it for one year here.
* -newkey rsa:2048: This specifies that we want to generate a new certificate and a new key at the same time. We did not create the key that is required to sign the certificate in a previous step, so we need to create it along with the certificate. The rsa:2048 portion tells it to make an RSA key that is 2048 bits long.
* -keyout: This line tells OpenSSL where to place the generated private key file that we are creating.
* -out: This tells OpenSSL where to place the certificate that we are creating.
As we stated above, these options will create both a key file and a certificate. We will be asked a few questions about our server in order to embed the information correctly in the certificate.

Fill out the prompts appropriately. The most important line is the one that requests the Common Name (e.g. server FQDN or YOUR name). You need to enter the domain name associated with your server or your server's public IP address.

The entirety of the prompts will look something like this:
```
Country Name (2 letter code) [US]:LK
State or Province Name (full name) [Some-State]:Western
Locality Name (eg, city) []:Colombo
Organization Name (eg, company) []:example inc.
Organizational Unit Name (eg, section) []:project1-example
Common Name (e.g. server FQDN or YOUR name) []:app-kibana
Email Address []:admin@your_domain.com
```
Both of the files you created will be placed in the appropriate subdirectories of the /etc/ssl directory.

While we are using OpenSSL, we should also create a strong Diffie-Hellman group, which is used in negotiating Perfect Forward Secrecy with clients.

We can do this by typing:
```
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048
```
This may take a few minutes, but when it's done you will have a strong DH group at /etc/ssl/certs/dhparam.pem that we can use in our configuration.

#### 4.2 Update reverse proxy configuration to use SSL.
Replace the content in /etc/nginx/conf.d/kibana.conf with the following:
```
server {
    listen 8000;
    return 301 https://$host$request_uri;
}

server {
    listen 443 http2 ssl;
    listen [::]:443 http2 ssl;

    server_name app-kibana;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;

    ########################################################################

    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
    ssl_ecdh_curve secp384r1;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    # Disable preloading HSTS for now.  You can use the commented out header line that includes
    # the "preload" directive if you understand the implications.
    #add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";
    add_header Strict-Transport-Security "max-age=63072000; includeSubdomains";
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;

    ##################################

    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/kibana.users;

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
### 5.Configure reverse proxy to to Cerebro.
Cerebro runs on port 9000 by default and we are going to configure that to be available on port 9100 with SSL and http authentication.

Use htpasswd to create an admin user, called "cerebroadmin" (you should use another name), that can access the Cerebro web interface
```
sudo htpasswd -c /etc/nginx/cerebro.users cerebroadmin
```
Enter a password at the prompt. Remember this login, as you will need it to access the  Cerebro web interface.

Copy the /etc/nginx/conf.d/kibana.conf configuration file and create /etc/nginx/conf.d/cerebro.conf 
Now change the following lines in the cerebro.conf file as below.
```
server {
    listen 8000;
    return 301 https://$host$request_uri;
}
```
Change above section as below:
```
server {
    listen 8100;
    return 301 https://$host$request_uri;
}
```
Again changes in the below section:
```
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/kibana.users;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
```
As 
```
    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/cerebro.users;

    location / {
        proxy_pass http://localhost:9000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
```

Now reverse proxy has been configured to both services. You can specify services in different servers also by changing the ip from "localhost" to relevant ip of the particular server.