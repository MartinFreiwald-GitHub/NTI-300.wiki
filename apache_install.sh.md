  
yum install httpd
systemctl enable httpd
systemctl start httpd
yum install mod_ssl
systemctl restart httpd 
