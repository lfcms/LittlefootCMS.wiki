## Littlefoot Manual

LittlefootCMS is a PHP based content management system built on a lightweight framework.

### 1. Installation

#### 1.1. Prerequisites

LittlefootCMS requires a [LAMP](https://www.google.com/search?q=lamp+tutorial) or [WAMP](https://www.google.com/search?q=wamp+tutorial) server running [PHP 5.5 or higher](http://php.net/supported-versions.php). You can either do this your self or [buy web hosting](https://www.google.com/search?q=buy+web+hosting) with it preconfigured.

#### 1.2. Procedure

Ideally this will be in softaculous. But here is how you do it manually:

1. 1) Set up a server per the prerequisites above and gain either FTP or Shell acces.
1. 2) Unzip [littlefoot.zip](http://littlefootcms.com/files/download) to your [document root](https://www.google.com/search?q=document+root) or whatever subfolder you will use for the littlefoot installation..
 1. 2a) Alternative files: [ [tar.gz](http://littlefootcms.com/files/download/littlefoot.tar.gz) | [-dev.zip](http://littlefootcms.com/files/download/littlefoot-dev.zip) | [-dev.tar.gz](http://littlefootcms.com/files/download/littlefoot-dev.tar.gz) ]
1. 3) Visit http://YOURDOMAIN.COM/littlefoot/ 
 1. (*replace YOURDOMAIN.COM with your actual domain*)
1. 4) You will be prompted for MySQL database credentials
 1. 4a) If you need to create a database in cPanel first, <a href="https://www.google.com/?gws_rd=ssl#q=create+mysql+database+in+cpanel">follow these instructions</a><br />
1. 5) After entering all the database information, provide an admin password, click Install.

You should now be presented with the Littlefoot Admin Interface. Read about how to use it below:


### 2. [[Admin Interface]]

There are 6 default administrator sections: Dashboard, Skins, Plugins, Users, ACL, and Settings. Each of these sections will allow you to manage your website content. Beyond these tools, certain apps may come with an administration section to manage them, which is accessible in the admin just below the built-in systems noted above.

* [[Dashboard]]
* [[Skins]]
* [[Plugins]]
* [[Users]]
* [[Access]]
* [[Settings]]
* [[Store]]
* [Report Bug](https://github.com/eflip/LittlefootCMS/issues)

### 3. Development

* [Littlefoot PHP Doc](http://littlefootcms.com/docs/namespaces/lf.html)
* [Littlefoot CSS](http://littlefootcms.com/theme/)

### 4. Tutorials

#### 4.1. Skins

* [LFCSS: Start Simple](http://littlefootcms.com/theme/)
* [[Developing Skins]]
* [[Cheat Sheet]]

#### 4.2. Apps

* [[Set Up Development Environment]]
* [[Hello World]] \(index.php)
* [[Admin]]
* [[PHP]]
* [[Debug]]
* [[API]] // framework

#### 4.3. Writing Plugins

* [[Developing Plugins]]