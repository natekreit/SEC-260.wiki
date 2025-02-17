# Description
Use this guide to help create a web server with a cert and CA.

# Steps
## Basic Overview
1. Set up the Certificate Authority on the CA server.
2. Generate the private key and CSR on the Web Server.
3. Transfer the CSR to the CA and have the CA sign it.
4. Copy the signed certificate back to the Web Server.

## Commands
#### CA
* dnf install openssl
1. mkdir -p /root/ca
2. cd /root/ca
3. openssl genrsa -out ca.key 2048
4. openssl req -new -x509 -key ca.key -out cacert.pem

#### Web Server
1. openssl genrsa -out websrv.key 2048
2. openssl req -new -key websrv.key -out websrv.csr
3. scp websrv.csr root@10.0.17.63:/root/ca

#### CA
1. openssl x509 -req -in websrv.csr -CA cacert.pem -CAkey ca.key -CAcreateserial -out websrv.crt
2. scp websrv.crt root@10.0.17.18:/root/

#### Web Server
1. dnf install mod_ssl
2. apachectl restart httpd apachectl -M | grep ssl

3. cp websrv.crt /etc/pki/tls/certs
4. cp websrv.key /etc/pki/tls/private

5. vi /etc/httpd/conf.d/ssl.conf
* Edit SSLCertificateFile: /etc/pki/tls/certs/websrv.crt
* Edit SSLCertificateKeyFile: /etc/pki/tls/private/websrv.crt
* Edit SSLCACertificateFile: /path/to/cacert.pem

#### Update FW
1. firewall-cmd --permanent --add-service=https
2. firewall-cmd --reload

#### Restart Apache
1. vi /etc/httpd/conf/httpd.conf
* Change ServerName: http://[hostname]:[port]
1. systemctl restart httpd
2. apachectl configtest
3. httpd -M | grep ssl