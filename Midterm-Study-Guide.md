# Description
Practice these steps to prepare for midterm

## Update machines (MAY NOT NEED)
* yum update 

# Create Web Server
* yum install -y httpd
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --reload
* firewall-cmd --query-port=80/tcp
* systemctl start httpd
* systemctl enable httpd
* systemctl status httpd

## Test Page
curl "http://[WEBSRV_IP]" | grep "Test Page"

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

## Lynx Web Browser
1. dnf install -y dnf-plugins-core
2. dnf install -y epel-release
3. dnf config-manager --set-enabled powertools
4. dnf install -y lynx

## Launch Web Browser
* lynx http://[WEBSRV_IP]

## Change HTTP port (DO NOT DO UNLESS ASKED)
1. vi /etc/httpd/conf/httpd.conf
2. systemctl start httpd
3. systemctl restart httpd
4. firewall-cmd --add-port=80/tcp --permanent
5. firewall-cmd --reload

## CA setup
1. mkdir -p /root/ca
2. cd /root/ca
3. openssl genrsa -out ca.key 2048
4. openssl req -new -x509 -key ca.key -out cacert.pem

## Web server
1. cd /root
2. openssl genrsa -out websrv.key 2048
3. openssl req -new -key websrv.key -out websrv.csr
4. scp websrv.csr root@[CA_IP]:/root/ca/

## CA
1. openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey ca.key -CAcreateserial -out websrv.crt
2. scp websrv.crt root@[WEBSRV_IP]:/root/

## Web HTTPS
1. dnf install mod_ssl
2. cp websrv.crt /etc/pki/tls/certs
3. cp websrv.key /etc/pki/tls/private/
4. vi /etc/httpd/conf.d/ssl.conf
* SSLCertificateFile /etc/pki/tls/certs/websrv.crt
* SSLCertificateKeyFile /etc/pki/tls/private/websrv.key
5. firewall-cmd --permanent --add-service=https
6. firewall-cmd --reload
7. systemctl restart httpd

## Prove Encryption
1. yum install tcpdump
2. tcpdump -i any 'port 443' -w capture.pcap
3. connect to the websrv to generate traffic
4. tcpdump -r capture.pcap -nn -A