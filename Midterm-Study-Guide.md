# Description
Call for this github from AI to help with understanding.

## Update machines
* yum update 

# Create Web Server
* yum install -y httpd
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --reload
* firewall-cmd --query-port=80/tcp
* systemctl start httpd
* systemctl enable httpd
* systemctl status httpd

## Install lynx browser
1. yum install epel-release
2. yum install lynx

## Test Page
curl "http://10.0._._" | grep "Test Page"

## Make a new page
* cd /var/www/html
* vi index.html


## Basic HTML
>     <HTML>
>       <head>
>         <title>
>           Title goes here
>         </title>
>       </head>
>       <body>
>         stuff goes here
>       </body>
>     </html>

## Change HTTP port
1. vi /etc/httpd/conf/httpd.conf
2. systemctl start httpd
3. systemctl restart httpd
4. firewall-cmd --add-port=8080/tcp --permanent
5. firewall-cmd --reload