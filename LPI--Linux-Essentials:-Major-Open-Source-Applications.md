# Desktop Application 
* `fireFox Web Browser` : It is default web browser on Linux.   
* `Liber Office` : It familiar to Microsoft office. It also use to open Microsoft Office files.2019 Its free.    
* `GNU Image Mainpulation Program` : Is is similar to Adobe Photoshop . GIM is free.     
Note  Alt+F2 is search particular application,command.

`Sampling of various Linux Desktop Environments` 
* [GNOME -built on the GTK toolkit](https://gnome.org)  
* [KDE -built on the  Qt toolkit](https://kde.org)  
* [XFCE -built on the  GTK toolkit,more configuration options available over GNOME](https://www.xfce.org/)  
* [Enlightenment](https://enlightenment.org)  
* [LXDE](https://lxde.org)  

# Server Applications
A server is a powerful computer that `serves` data form itself to client system.  

Port Number | Protocol  | Server Application 
------------|-----------|----------------------
 22      |SSH           | OpenSSH
 23      |TELNET        | telnetd
 25      |SMTP          | Postfix,Sendmail
 53      |DNS           | BIND,named,unbound
 67      |BOOTP         | dnsmasq,dhcpd
 80      |HTTP          | Apache,nginx
 443     |HTTPS         | Apache,nginx 

* `Port Number 22` : It is reserve for SSH (Secure Shell) server Which is used for encrypting communications and opening a remote shell between a client and server .It is also use for securely copying file for desktop or client system to server.
    
* `Port Number 23` :  It is reserve for telnetd Which is used for unencrypted text communication.  
`Port Number 25` : It is reserve SMTP (Simple Mail Transport Protocol) Which is used for e-mail routing between  
 mailservers .Application Sending mail form system to other mail server.  
* `Port Number 53` : It is reserve for DNS (Domain Name Server) which is used to change server hostname to IP address.   
* `Port Number 67` : It is reserve for BOOTP (BootStrap Protocol) server which is used network environment.It automatically assign an IP address to client system using DHCP (Dynamic Host Configuration Protocol). 
* `Port Number 80` : It is reserve for HTTP  (HyperText Transfer Protocol) which is used for encrypting communications between a client and server to serve web pages.  
* `Port Number 443` :  It is reserve for HTTPS  (Hypertext Transfer Protocol Secure) .It is secure version of HTTP.   
*  File Server 
1) NFS ( Network File Server ) : common on many UNIX-style operating system which is used to sharing file between client system to server.
2) Samba/CIFS : ( Common Internet File System ) open source implementation of Microsoft's Server Message Block Protocol.This is give the ability  to Linux server to serve file to windows client system on same network.
* Database server
1) MySQL/MariaDB : MySQL ( now owned by oracle ) is one of the world's most popular open source database management server.MariaDB is a clone of MySQL not owned by oracle and today it is develop by open source   
2) PostgrSQL : A bit more advance open source database management system.It is use many purpose such as back-end of  
 website on internet.  
* CUPS 
common UNIX Printing system : Open source Print server,Primarily developed by apple . This give a client on a network the 
ability to print a shared network printer using same server.