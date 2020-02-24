![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s8-client-server-1/Cover/Cover.png)

# Session 8: Client-Server 1

* **Time**: 2h
* **Date**: Tuesday, Feb-25th-2020
* **Goals**:
  * TODO

## Contents

* [Introduction](#introduction)  
* [Introduction to the client-server model](#introduction-to-client-server-model)  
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

## Introduction

Now that we **master** the tools (pycharm, github) and we have recalled how to **program in python**, it is time to learn how to create our own applications capable of **communicating** between them. There are many concepts that we should learn in order to **fully understand** how the communications work

In this session we will **introduce** all these concepts. **DON'T PANIC!** We will use them during all the course. Therefore, you will have time to learn them. What is important is that you **practice**. And do the exercises many times. The more you repeat the exercises, the more you will learn

## Introduction to client-server model

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s8-client-server-1/client-server-01.png)

The **model** we are using for communicating our apps is called **client-server**. In this model, there is one application, called the **server**, which purpose is to attend the **requests** of the **clients**. Usually there are many clients

The **client** is the app that **initiates the conversation**. It sends a messages **requesting** something to the server and the server response with another message, known as the **response message**

Let's identify a**ll the parts** that are needed for this communication to happen:

* The client need to identify the computer where the server is running. It needs its **"address"** (IP Address)
* This address is **not unique**. It depends on the network interface. You may have one, or two, and they may change. 
* Inside the computer there are **many apps running** at the same time. You have to specify to which app you want to access. It is called the **port**
* How can we send information to another app from our apps? We need and object to send the information. It is called a **socket**
* The **client** and the **server** can be in the **same computer** (we sill do it for developing our clients and server from our computer, without having to use two different computers. This is good, because you will be able to test your projects from your home)

## Exercises

TODO

### Exercise 1


### Exercise 2


## END of the session

The session is finished. Make sure, during this week, that everything in this list is checked!

* [ ] You have all the items of the session 5 checked!
* [ ] Your working repo contains the **Session-06 Folder** with the following files:
  * [ ] test-01.py
  * [ ] seq-01.py
  * [ ] test-color.py
  * [ ] Ex1.py
  * [ ] Ex2.py
  * [ ] Ex3.py
  * [ ] Ex4.py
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