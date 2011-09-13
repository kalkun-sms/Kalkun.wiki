Before installing Kalkun, you must met all of following requirement.

## Hardware
* A computer (PC or laptop) and
* Phone/modem, see tested phone on [gammu phone database](http://wammu.eu/phones/). 

## Operating system   
Kalkun should works on any operating system (OS), as long as the OS can run all required software below (like apache, PHP, MySQL, gammu-smsd, etc), known works OS is Microsoft Windows, GNU/Linux distribution (Ubuntu, fedora, SLAX, etc), and Mac OS X. 

## Web Server   
Because Kalkun is web based, you need a web server to run it. Any web server will works as long as it support PHP, known works web server is apache 2, lighthttpd, nginx, and IIS. 

## PHP 5.x   
Kalkun is built with PHP, so you need to install it with this modules enabled: mysql, hash, session, mbstring, and json. cURL is optional.
You also need php-cli to run the "daemon".   

> Kalkun will check all PHP requirement (except php-cli) when you perform installation.    

## Database server    
Currently supported database:     

* MySQL version 5.x or higher 
* SQLite3 
* PostgreSQL version 8.x or higher 
  
> **HINTS:** If you have clean installation, you can skip 3 step above by installing packaging tools like XAMPP, PHPTriad, etc.   

## Gammu-smsd   
[Gammu-smsd](http://wammu.eu/smsd/) is the sms engine that retrieve/deliver your messages, in short word: Kalkun 'only' manage database that already given by gammu-smsd, off course with additional database schema to build complete sms management system. 

## Modern web browser   
On the client side, you need modern web browser that support javascript/AJAX and cookies enabled. Known web browser to works is:     

* Firefox 3 or higher 
* Safari 4 or higher 
* Chrome 10 or higher 
* Opera 9 or higher 