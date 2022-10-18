_In this section, you will learn how to hack a Database through a post-type application by using a malicious SQL Query._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8080_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/gZfZmnn"><img src="https://i.ibb.co/Kxfxb11/springxssunpro1.png" alt="springxssunpro1" border="0"></a>

4. Write whatever you want on the Title field and copy the following code on the Description field:

`'); ALTER TABLE post RENAME hacked; (SELECT * FROM post where '1'='1`

<a href="https://ibb.co/4mMs037"><img src="https://i.ibb.co/tmcZ1F4/Spring-1.jpg" alt="Spring-1" border="0"></a>

5. Click on "Submit".

<a href="https://ibb.co/jgxwKsQ"><img src="https://i.ibb.co/t8N2fFv/Spring-1-protectedpng.png" alt="Spring-1-protectedpng" border="0"></a>

As you can see, the data was saved successfully, even though you have entered a SQL query, the Web Application is protected against any query inserted in the Web Application' Database.

## Checking Database

1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_1a. Expand "**blog.**"_

_1b. Expand "**blog_spring.**"_

_1c. Click on "**post.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/jzCw449/Spring-1-5-protectedpng.png" alt="Spring-1-5-protectedpng" border="0"></a>

<a href="https://ibb.co/1vsLG7d"><img src="https://i.ibb.co/VjHtYJQ/Spring-2-protectedpng.png" alt="Spring-2-protectedpng" border="0"></a>

**_With this project, you avoided a SQL query being executed in the Database making issues like data erasing, data leaking, etc._**

## Applied Code to Protection

Spring can be initialized with different dependencies, so we decided to use an ORM system to protect against SQL Injection automatically named _Spring Data JPA_, lines 60 and 61 - [Pom.xml](https://github.com/FrameworksSecurity/SpringWithProtection/blob/master/pom.xml). 

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Hg1nxFw/Spring-4-protected.png" alt="Spring-4-protected" border="0"></a>

<a href="https://ibb.co/kyBNr6H"><img src="https://i.ibb.co/9vgQf38/Spring-5-protected.png" alt="Spring-5-protected" border="0"></a>