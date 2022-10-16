_In this section, you're going to learn how to protect a post-type application from malicious javascript code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8080_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/gZfZmnn"><img src="https://i.ibb.co/Kxfxb11/springxssunpro1.png" alt="springxssunpro1" border="0"></a>

4. You'll see a simple form, write whatever you want on Title Field, and copy the following code on Description Field:

`<script>alert("Hi, Lack of Security");</script>`

_This script should execute a Pop-Up with the message "Hi, Lack of Security", which it's not going to happen because the application is protected._

<a href="https://ibb.co/SyGT41k"><img src="https://i.ibb.co/C8Dd3Xj/XSS-Nuevo.jpg" alt="XSS-Nuevo" border="0"></a>

5. Save by clicking on _"**Submit**"._

<a href="https://ibb.co/n0P54k4"><img src="https://i.ibb.co/mBNMdzd/sdsds.png" alt="sdsds" border="0"></a>

_As you can see, The Web Application saved the data successfully. The previous code `<script>alert("Hi, Lack of Security");</script>` should have executed a Pop-Up but It was saved as plain text instead._

## Checking Database

_You can confirm that the information saved through the previous form is in the Database._

_1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity just log in again by writing in username **_root_** and clicking on "Go")._

_1a. Expand "**blog.**"_

_1b. Expand "**blog_spring.**"_

_1c. Click on "**post.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/MsBcBWg/springxssunpro3.png" alt="springxssunpro3" border="0"></a>

<a href="https://ibb.co/hX9khx1"><img src="https://i.ibb.co/dbMS1sJ/xss5.jpg" alt="xss5" border="0"></a>

**This means that the text you entered was saved successfully as plain text and not as a script.**

## Applied Code to Protection

Spring Boot is using thymeleaf as template engine, the one we are using is "**th:text**" (Line 14 and 16) which escapes the value given to the HTML form, therefore, this web application can be protected against XSS attacks.

<a href="https://ibb.co/T80Fg2S"><img src="https://i.ibb.co/pzK9Lw8/thtext.png" alt="thtext" border="0"></a>
