# Desktop Application 
* `fireFox Web Browser` : It is default web browser on Linux.   
* `LibreOffice` : It familiar to Microsoft office. It also use to open Microsoft Office files.2019 Its free.    
* `GNU Image Mainpulation Program` : Is is similar to Adobe Photoshop . GIM is free.   
     
Note  Alt+F2 is search particular application,command.

`Sampling of various Linux Desktop Environments`  
1. GNOME  more distribution is provide GNOME desktop by default.   
1. KDE Default on openSUSE  .Also install KDE on Kubuntu.     
1. XFCE Default on Fedora    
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
    
* `Port Number 25` : It is reserve SMTP (Simple Mail Transport Protocol) Which is used for e-mail routing between mail   servers.  Application Sending mail form system to other mail server.  
* `Port Number 53` : It is reserve for DNS (Domain Name Server) which is used to change server hostname to IP address.   
* `Port Number 67` : It is reserve for BOOTP (BootStrap Protocol) server which is used network environment.It automatically assign an IP address to client system using DHCP (Dynamic Host Configuration Protocol). 
* `Port Number 80` : It is reserve for HTTP  (HyperText Transfer Protocol) which is used for encrypting communications between a client and server to serve web pages.  
* `Port Number 443` :  It is reserve for HTTPS  (Hypertext Transfer Protocol Secure) .It is secure version of HTTP.   
*  File Server 
1) NFS ( Network File Server ) : common on many UNIX-style operating system which is used to sharing file between client system to server.
2) Samba/CIFS : ( Common Internet File System ) open source implementation of Microsoft's Server Message Block Protocol.This is give the ability to Linux server to serve file form windows client system on same network.
* Database server
1) MySQL/MariaDB : MySQL ( now owned by oracle ) is one of the world's most popular open source database management server.MariaDB is a clone of MySQL not owned by oracle and today it is develop by open source   
2) PostgrSQL : A bit more advance open source database management system.It is use many purpose such as back-end of website on internet.  
* CUPS (common UNIX Printing system) : Open source Print server Primarily developed by apple . This give a client on a network the 
ability to print a shared network printer using same server.

# Development Languages  
* Managing an open source project,
 1) `cathedral model` : Restrictive,source code release when software is released. source code Only available active developer which is working on this application .
2) `Bazaar model` : open more,source code is always available via web. Linux kernel follow this model . example Github.

* Development language categories   
  
`compiled language` : The compiler language take source code and compile into binary format which is read by computer.It is typically fast as compare to interpreter. If the application is run different computer then again recompile the source code to run the application. Because each operating system have different ways to read 0,1 (binary language) .
Example of  compiled language C,C++.  

`Interpreter language` : The Interpreter language take source code and directly communicate to operating system without using compiler.If the Application is run different computer then it run but the interpreter version of both computer is same. It slower then compiler program.
Example of  Interpreter language Python,Java,Perl,PHP.  

`Assembly language` : Write the program which is read directly to the processor.This program is not run other computer without modification of the program. The Assembly language is machine specific.    

# Package Management Tools and Repositories   
* Definition : A method of installing software on a Linux system.  
  
Package manager which is piece  of software that tracks what programs and libraries are already install will download the software from the location of internet known as `Repository`.   
Each distribution has own repository.
The software is require some file or piece of library is called `Dependency` which is search on the system or download on the internet. 
* What constitutes a package ?  
1) Dependency information : What other software is required for whatever is in the package to work ?   
2) Version information :  package name and releasing version.  
3) Architecture information : What type of CPU is this package made for ? 
* Package Management Method  
1) `Installing form source code` : TO download the tarball file directly from source.Tarball is the package of files a user download the tarball extract the contents and compile the source code itself. Some tarball is script which run the user and it follow some instruction. slack  and Gentoo is follow this installation method.  
2) `pre-built package` : RAM and .deb etc.     
 
 a) Red Hat Enterprise Linux and SUSE Package Manager : Use RAM
   1) Denoted by .rmp file extension. 
   2) Use on the following distribution.
         * Red Hat Enterprise Linux
         * Fedora 
         * CentOS
         * SUSE
         * OpenSUSE 
           
   * Packages are installed via command line or graphical tools.   
     * YUM ( command line ) : Red Hat Enterprise Linux,Fedora,CentOS. 
     * GNOME software  ( graphical ) : Red Hat Enterprise Linux,Fedora,CentOS.    
     * Zypper ( command line ) :SUSE,OpenSUSE.  
     * YeST ( graphical ) : SUSE,OpenSUSE.    
  
b) Debian : Use .deb   
  1) Denoted by the .debb file extension.   
  2) Use on the following distribution.  
        * Debian   
        * Ubuntu
        * Linux Mint
        * Elementary Os
   * Packages are installed via command line or graphical tools.   
       * Aptitude ( Command line )
       * GNOME software ( graphical ) 

* Software Updates/Upgrades   
1) Modern distributions check periodically for updates.  
2) A notifications will then appear on the screen if in a graphical desktop.  
3) The user has the option to approve the updates.  
# YUM Package Management 
definition : yum work with the repositories configured on the system to  install/remove/update package and their dependency.  
* YUM ( Yellowdog  Updater and Modified )    
`Search software` # yum search softwarename      
`information about softwarename ` # yum info softwarename  
`install software` # yum install softwarename    
`verifying software installation` # yum list installed softwarename     
`check software dependency` # deplist softwarename      
`Remove the software all dependency is not remove it may be needed by other software` # yum remove softwarename     
`Remove all dependency of software ` # yum autoremove softwarename   
`Search the which directory of software in system ` # which softwwarename     
`List of repository with number of package in system` # yum repolist    
* Repository information save on text under particular directory. # cd /etc/yum.repos.d  
----------------------------------------------------------------------------------------------
Advance not require by LPI   
 ` Check the Repository information` # less CentOS-Base.repo  
-------------------------------------------------------------------------------------------------
`Clean the file for the update` # yum clean all   
`Update the system` # yum update
 # RPM Package Management   
Definition : rmp is use to download a specific files and their.  
`install software` # rmp -i filename.rpm .This is not show the file and install but the error is show if occur at time.  
`install software` # rmp -ivh filename.rpm . the `v` option show conformation of install software and `h` option show the progress of installation .  
For Example: # rmp -ivh links-2.13-1.e17.x86_64.rpm .links is file name,version of application 2.13-1.e17 86_64 system architecture.  
`verifying files installation` # which softwwarename   
`details of files` # rmp -q filename   
`Full details of files` # rmp -qi filename    
`What package is install on file` # rpm -ql filename        
`What documentation is install on file`  # rpm -qd filename      
* If use rmp to install the file does not require to download any extra dependency.  
`What are dependency on file`  # rmp -qR filename  
`Check dependency on file before installation`  # rmp -qpR filename.rpm   
`update the rmp files` # rmp -Uvh filename.rpm   
`erases rpm file package on the system`  # rpm -e filename  
`Test files is remove or not on the system `  # rpm --test -e filename 
# APT Package Management
* Different between YUM and APT is `apt` download single file and `yum` download multiple files.     
* update the system in debian go to the repository and update list of package which are available .This synchronize a list what are available of the repository a cache files on the system. This way to install the application your cache get sarch instant of calling the repository.  
 * location of source is cd/etc/apt/sources.list 
`update system` # apt update   
`search recent cache files of package `# apt -cahe search <package name>  
`install package ` # apt install package  <package name>   
` verifying package` which <package name>  
`remove package ` # apt remove <package name>  
`remove all configuration after remove the application `  # apt remove --purge  
`remove all dependency which not use  `  # apt autoremove   
`update the system after update cache files`# apt upgrade   
`full update system ` # apt full-upgrade
# dpkg Package Management  
`check all software which already install in system `# dpkg --get--selections    
`check the specific software in already install or not `# dpkg --get--selections packagename     
`check package name of software` # dpkg-deb -I debian file.deb       
`check contents of package ` # dpkg-deb --contents  debian file.deb      
`install package but first update system `   # dpkg -i debian file.deb     
`update the system ` # apt update    
`Needed files upgrade` # apt -f upgrade      
`remove package ` # dpkg -r package name     
`check package is install` # dpkg -l package name       
`delete extra dependency and configuration` # dpkg -p package name    



 
