Welcome to the cloudera-quickstart-docker-compose wiki!

#notetoself  
Hortonworks HDP 2.6.5  
ssh root@localhost -p 2222  
w/p hadoop  
su - maria_dev  
[root@sandbox-hdp ~]# systemctl stop mysqld  
[root@sandbox-hdp ~]# systemctl set-environment MYSQLD_OPTS="--skip-grant-tables --skip-networking"  
[root@sandbox-hdp ~]# systemctl start mysqld  
mysql -u root  

FLUSH PRIVILEGES;  
ALTER USER 'root'@'localhost' IDENTIFIED BY 'hadoop';  
FLUSH PRIVILEGES;  
QUIT;  

systemctl unset-environment MYSQLD_OPTS  
systemctl restart mysqld  
exit  

/usr/sbin/ambari-admin-password-reset  