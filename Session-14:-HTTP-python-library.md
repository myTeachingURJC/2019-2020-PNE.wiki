![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s14-http-module-1/Cover/Cover.png)

# Session 14: HTTP python library

* **Time**: 2h
* **Date**: Tuesday, March-17th-2020
* **Goals**:
  * 

## Contents

* TODO
* [Exercises](#exercises)
  * [Exercise 1](#exercise-1)  
  * [Exercise 2](#exercise-2)
  * [Exercise 3](#exercise-3)  
  * [Exercise 4](#exercise-4)  
* [End of the session](#end-of-the-session)
* [Author](#author)
* [Credits](#credits)
* [License](#license) 

# Introduction

TODO

## Exercises

All the exercises and experiments performed during this session should be stored in the **Session-12 folder**

### Exercise 1

* **Filename**: Session-12/exercise-1.txt
* **Description**: A Text file in which you should write down you answers to the exercise 1

Run the **web-server-2**. Open the browser and connect to the URL:  **http://127.0.0.1:8080/hello**. Answer the following questions:

* Which is the request line?
* Which is the resource name that the client is asking for? (Path)

Repeat the exercise for this URL:  **http://127.0.0.1:8080/file.html**

Repeat the exercise for this URL:  **http://127.0.0.1:8080/hi/there?name=virus&type=corona**

What should be the URL that we have to write in the Browser for accessing the /dna/u5 resource?

### Exercise 2

* **Filename**: Session-12/we-server-Ex2.py
* **Description**: It is the web-server-2.py server, modify so that the **Content-Type** header has the value: **text/plain**

**Run** the server and use the **curl tool** to confirm that the response message has the new header:

```
< Content-Type: text/plain
```

Try to connect from the Browser. What happens? Could you see the web page? (is the page green?)

### Exercise 3

* **Filename**: Session-12/we-server-Ex3.py
* **Description**: It is the web-server-2.py server, modified so that the **Content-Length** header has the value: **5**

When you connect from the browser without any change in the Content-Length you will see the Green server... but What happens when you modify the Content-Length?

Test it with the curl command. Could you see the HTML message?

### Exercise 4

* **Filename**: Session-12/we-server-Ex4.py
* **Description**: It is the web-server-2.py server, modified so that it reads the **index.html** file and sends it as a response to the client
* **Filename**: Session12/index.html
* **Description**: The HTML page of the Green server, in a file

```html
<!DOCTYPE html>
    <html lang="en" dir="ltr">
      <head>
        <meta charset="utf-8">
        <title>Green server</title>
      </head>
      <body style="background-color: lightgreen;">
        <h1>GREEN SERVER</h1>
        <p>I am the Green Server! :-)</p>
      </body>
    </html>
```

When you connect from the browser, you will se the Green server web page

Once it is working, modify the file **index.html** so that the message that appears is: "I am the Green Server! :-) (MODIFIED BY ME!!!!)"


## END of the session

The session is finished. Make sure, during this week, that everything in this list is checked!

* [ ] You have all the items of the session 11 checked!
* [ ] Your working repo contains the **Session-12 Folder** with the following files:
  * [ ] echo-server.py
  * [ ] web-server-1.py
  * [ ] web-server-2.py
  * [ ] exercise-1.txt
  * [ ] web-server-Ex2.py
  * [ ] web-server-Ex3.py
  * [ ] web-server-Ex4.py
  * [ ] index.html

* [ ] All the previous files have been pushed to your remote Github repo


# Author

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Credits

* [Alvaro del Castillo](https://github.com/acs). He designed and created the original content of this subject. Thanks a lot :-)

# License

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Links

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)