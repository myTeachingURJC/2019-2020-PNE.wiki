![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/Cover/Cover.png)

# Session 1: Tools-I

* **Time**: 2h
* **Date**: Wednesday, Jan-29th-2020
* **Goals**:
  * Brief introduction to Github
  * Create your first repository
  * Learn how to access to github from the Pycharm IDE
  * Testing the "Hello world" program in Pycharm

# Contents

* [Introduction](#introduction)  
* [Watching the Teacher's screen on your computer](#watching-the-teachers-screen-on-your-computer)  
* [Introduction to Github](#introduction-to-github)  
  * [Our Github's account](#our-githubs-account)  
  * [Playing with repositories](#playing-with-repositories)  
  * [Wikis](#wikis)  
  * [Downloading all the files in a repo](#downloading-all-the-files-in-a-repo) 
  * [Creating a working repo](#creating-our-working-repo)  

TODO
* [End of the session](#end-of-the-session)
* [Authors](#authors)
* [Credits](#credits)
* [License](#license)

## Introduction

In the **Programming in Network Environment** subject we will learn how to create programs capable of **communicating** one to other through Internet

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/intro-01.png)

But first, we need to learn about the tools we are going to use: [Github](https://github.com/), [Python](https://www.python.org/), [Firefox](https://www.mozilla.org/es-ES/firefox/new/) and [Pycharm](https://www.jetbrains.com/es-es/pycharm/download) (Community Edition)

## Watching the Teacher's screen on your computer

This Subject is mainly **practical**: the only way to learn how to program is programming! The Teacher will be using the computer all the time. In order to watch it better, you can **connect to the Teacher's desktop** to see all the stuff. Just follow these steps:

(**Note for the Teacher**: Execute the script *share-screen*)

* Click on the upper left corner, in the **Activities** menu
* In the **search box** write: "Visor". You will see the icon in the left. **Click** on it

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-01.png)

* You will seee the **Desktop Viewer** blank Window:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-02.png)

* Click on **Conectar** (in the top)
* Select the **VNC protocol** (Protocolo VNC)
* Click on **Buscar** (Search): There appear all the machines to which desktop you can connect. Chose the one that says something like "Obijuan's remote desktop" (Escritorio remoto de Obijuan)
* Finally, click on **Conectar** (Connect), in the bottom right corner

All the process can be seen in this **animation**:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-03.gif)

**You are watching the Teacher's screen now!** My recomendation is that you place the **Teacher's screen** on your right in real size. Use the left space for working. The Teacher's desktop is in low resolution (because of the connection to the projector). Therefore you should have enough room in your screen for seeing all the details very clearly. You will not miss anything!

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/vnc-04.png)

Having the Teacher's windows on your desktop will allow you to **take screenshots** whenever you want or even **record your desktop**! It is your choice!

We are now ready to start our journey!

## Introduction to Github

Modern **programming projects** have thousand of lines of code and hundred of **developers** working on them. It is necessary to use **powerful tools** to manage it: [The revision control systems](https://en.wikipedia.org/wiki/Repository_(version_control)). The projects are located into a what we call a **repository**


Currently, the two most used controls systems are [Github](https://github.com/) and [GitLab](https://gitlab.com/). Both are based on the **opensource** engine called [git](https://es.wikipedia.org/wiki/Git), developed in 2005 by [Linux Torvalds](https://es.wikipedia.org/wiki/Linus_Torvalds), the creator of the [Linux Kernel](https://en.wikipedia.org/wiki/Linux_kernel)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/github-logo.png)  
![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/GitLab_logo.png)

In this **subject** we will focus on the use of **Github**

### Our Github's account

* Create your account on [Github](https://github.com/). Do not forget to send your **real name** and your **username** in the post in Aula Virtual

* Once you have your account, Github will enable a link to your profile. This is my link (username: Obijuan):

* **Link**: [https://github.com/obijuan](https://github.com/obijuan)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-01.png)

You can find a repository tap in the top. It will show you all your current repos. In your profile page Github places the most popular repos 

### Playing with repositories

Just to get familiar with Github, Let's see some of my repositories. Click on the [3D-parts](https://github.com/Obijuan/3D-parts) repo. This is the one I use for sharing all my **3D printable designs**. Anyone can download them, and print them on a **3D printer**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-02.gif)

The designs are stored in their own **folders**. We can organize every repository **as we want**, using all the folder we need. In the bottom part you will see images and texts. They are the contents of the **README.md** file, that we can add optionally in every folder or repo

Let's continue our journey through the repos!. Let's enter into this folder:  [2017-10-09-urjc-logo](https://github.com/Obijuan/3D-parts/tree/master/2017-10-09-urjc-logo)

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-03.png)

There are **3 files** and **3 folders**. Most of the files can be seen directly just by clicking on them. For example, let's click on the [Logo_URJC.png](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/Logo_URJC.png) file

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-04.png)

As it is a **png fil**e, Github shows it as an image. If we want to download it, just press the **Download** button in to top right

Any file from the repository can be downloaded. There is **no need for checking in**. No account is needed for browsing the report or for downloading any files from them

Let's see now this other file: [logo-urjc.svg](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/logo-urjc.svg). It is a drawing, in the [SVG](https://es.wikipedia.org/wiki/Gr%C3%A1ficos_vectoriales_escalables) vectorial format

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-05.png)

As this is a **text file** (the SVG files are written in plain text), instead of the Download button there is a **RAW Button**. If we want to download it, just click with the **right mouse button** and select the *save link as* option

If we enter the **STL** folder and click on the file [urjc-coin.stl](https://github.com/Obijuan/3D-parts/blob/master/2017-10-09-urjc-logo/stl/urjc-coin.stl), as it is a 3D design, Github will render it and allow us to **rotate** it and **change the point of view**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-06.png)

In this **animation** you can see our journey though this repository

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-07.gif)

#### Wikis

Optionally, a **wiki page** can be added to any repo for storing the documentation, and making the information more accesible to the users. For example, in the previous 3D-part repo, I have added a **index** with the most import 3D parts

If you want to **access the wiki**, just click on the **wiki tab**

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-08.png)

The wiki's link is also available: [https://github.com/Obijuan/3D-parts/wiki](https://github.com/Obijuan/3D-parts/wiki). It allows us to access it as if a standar. It looks like this:

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-09.png)
 
Now we can browse normally. The documentation that you are reading now, from the Programming  in Network Environment subject, is located **its own wiki page** at Github 🙂

From the [3D parts wiki](https://github.com/Obijuan/3D-parts/wiki), enter to the this design: [URJC Keyring/coin](https://github.com/Obijuan/3D-parts/wiki/Llavero-moneda-URJC). It is located on the same folder we saw before, but now you are looking at the wiki, that is easier for the users

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-10.png)

In this **animation** you can see our **journey** though the wiki

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-11.gif)

### Downloading all the files in a repo

You can download either individual files from the repo or all of them. Let's try the second option with this repo [RISC-V-FPGA](https://github.com/Obijuan/RISC-V-FPGA) (We do not use the previous repo because is too big and it will take us more time)

In the **main page** of the repo, click on the **Clone or Download** green button

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-15.png)

Select the **DOWNLOAD ZIP** option in the bottom of the new windows

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-16.png)

The browser will show us another window with the **file to download**. Click on the **OK** button

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-17.png)

The complete process is shown in this animation

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-18.gif)

In our Download folder there wil be the file **RISC-V-FPGA.zip**, which contains all of the files and folders of that repo. But, **Be carefull!**. It only contains the latest version of the files, not the repo itself. All the information regarding changes, revisions and versions is not there

We can **decompress** this file as usual to have access to all the files and folders

![](https://github.com/myTeachingURJC/2019-2020-CSAAI/raw/master/L01/github-19.gif)

### Creating our working repo

In this subject, all your work will be stored in a **public Github repo**. In this section we will create it from a **template repository**, which has beeen already configured

This is the repository. Click on the link to enter: [2019-2020-PNE-Practices](https://github.com/myTeachingURJC/2019-2020-PNE-Practices)

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/github-01.png)

You can see al the folders were you should store all your practices and work, as well as the **README.md** file. The firs step is to create a copy of this template repo in your Github's account. Press the green button: **Use this template**

Now we should chose a new for the repo.  In the upper left part you will see your **username** (in the pictures you will see mine (obijuan) but you should see yours) Use the same name of the template repo: **2019-2020-PNE-Practices**

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/github-02.png)

Write an optional description for the repo and click on the **Create repository from Template** button.

You will see a this screen: 

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/github-03.png)

After some seconds **your repository will be ready**. You can have a look at your main github page. It should looks like this, but with your username instead of mine:

![](https://github.com/myTeachingURJC/2019-2020-PNE/blob/master/s1-tool-1/github-04.png)

Our repo is ready for working!

In this **animation** you can see all the process:

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s1-tool-1/github-05.gif)

## About Github

Currently Github stores more than **90 Millions of projects**. These projects are **Opensource** and we are granted permission for studying, using and modifying them. You can find more information in the [Octoverse page](https://octoverse.github.com/)

* **Question 1**: Which are the Top 3 OpenSource projects? Find the answer in Octoverse
* **Question 2**: Which are the Top 3 programming languages?

Let's have a look, for example, at the [tensor flow project](https://github.com/tensorflow/tensorflow). In the Github page you will find a lot of useful information about the project: How it is organized in folder, the README file, the contributors, the source code

Spend some time **navigating** through the project

* **Question 3**: How many contributors are there up to now?
* **Question 4**: How many contributions? (Commits)
* **Question 5**: When was the latest contribution? By whom?
* **Question 6**: Can you find some python files?

## Github Repos

All the projects are stored in **Repositories**. Github let us navigate through the projects using a webpage. Let's have a look to the [FreeCAD project](https://www.freecadweb.org/). It is a tool for designing objects in **3D**, for later printing them using a **3D printer**

* **Demo 1**: A simple demo of use of Freecad: Showing the Silicon Athoms and crystals

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/Freecad-01.png)

* **Exercise 1**: Can you find the Freecad project in Github?
* **Question 7**: How many contributors are there up to now?
* **Question 8**: When was the latest contribution? By whom?
* **Question 9**: What programming language is used mostly?

## Organizations

An organization is a **group of repos**. For example, the FreeCAD project shown before, has different repositories, all of them belongs to the **FreeCAD organization**

Let's have a look at one of those repos: [FreeCAD-library](https://github.com/FreeCAD/FreeCAD-library). It contains a lot of 3D models, contributed by people from all around the wold

Github can render different type of files, making it easier to find the information you are looking for. For example, if you move to this folder: [soft-drink-can.stl](https://github.com/FreeCAD/FreeCAD-library/blob/master/Generic%20objects/soft-drink-can.stl) you will the **3D model** of a **soft-drink can**. You can also download the file very easily

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/Freecad-02.png)

## Github wikis

What you are **reading now**, this session, is located in a **wiki page** of a Github Repo. Check the top of the page. You will see that you are in the **wiki tab**, but there are more tabs. If you want to see the folders, go to the **Code tab**

Wiki pages allow us to write the **documentation of a project**, very easily. The pages should be written using the [Markdown format](https://guides.github.com/features/mastering-markdown/)

## Downloading a complete repo

A complete repo can be downloaded into your **local machine** in two ways:

* **Direct downloading**: Going to the code tap and clicking on the green button that says: Clone or Download. Then click on Download ZIP. You will get a compress file with all the project. You only have to decompress it into your computer

* **Cloning a repo**: The other way is called **Clone**. It is the method we will use in the next sessions for linking our local proyect with the one located in Github

### **Exercise 2**

 Download the repo asociated to this documentation (2018-19-PNE). Unzip it into your computer and have a look at the contents of the folders

**Congrats!** You've downloaded your first project from Github!

## Projects related to Biomedical Engineering

* **Exercise 3**: Search the github repositories for finding interesting projects related to biomedicine (use the keywords biomedicine, dna, drugs...)

* **Exercise 4**: Have a look at [this project](https://github.com/allanino/DNA)
  * **Question 4-1**: What's this project about?
  * **Question 4-2**: How many contributors are there?
  * **Question 4-3**: When was the last contribution done?
  * **Question 4-4**: Which program language is used?

## Your page in github

Each **developer** has its own **github page** in wich you can see the **repos**, **activity** and the **organizations** in which he/she is involved

This is [my github page](https://github.com/Obijuan)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s01_tools/obijuan-github-01.png)

## Exercise: Your account in github

* **Exercise 4**: Create your **account** in github. Then go to **Aula Virtual** and find the forum messaged with the subject: "Your account in Github". Response with your complete name and your github user

¡Welcome! ¡You are now ready to start using Github!

# Using the PyCharm IDE

For developing in python we are going to use the [PyCharm IDE](https://www.jetbrains.com/pycharm/download/?gclid=Cj0KCQiA-JXiBRCpARIsAGqF8wU4k1AvuaMc2tQ7gsbn23gdFIMNlczsnPDi-WyXa-cKkdUgxcbW7hYaAn2uEALw_wcB&gclsrc=aw.ds#section=linux) (Community edition) It is already install in the Linux machines in the 106 Lab

**Follow the instructions** given by the teacher

* **Open** the pycharm environment (Go to actividades and write pycharm. Select the Pycharm community edition (PC))

* **Create** a new project: **PNE_session-1**
* **Example 1**: Hello world (**hello.py**)
  * Execute it serveral times
  * Debug the hello world program step by step (Using the **STEP OVER** button)
* **Example 2**: Print the numbers from 1 to 20. One number per line (**print_numbers.py**)
  * Execute it
  * Execute it step by step (Using the **STEP OVER** button)
* **Exercise 3**: Write a python program, using pycharm, that perform the sum of the first 100 integer numbers (1+2+3...+100). Do it from the main program (**sum.py**)
* **Exercise 4**: Create a function called sum(n), which calculates the sum of the n first integers and returns the result. The main program should ask the user for the numbers to sum, and print the result (**sumN.py**)
   * Execute with different values of n
   * Execute step by step
* Learning about the **STEP INTO**: Execute step by step, but using the step INTO button
* Execute it using a **Breakpoint** inside the sum function
* **Exercise 5**: Write a program, called fibonacci.py, that calculates the nth term of the fibonacci series. You should implement the function fibonacci(n) and call it from the main program. The user should introduce the number of term to calculate
* **Exercise 6**: Write a program (fibonacci_sum.py) for adding all the fibonacci terms from 1 to n. It should call the previous fibonacci function. Ask the user to input the n value

# END of the session

At the **end of this session** you should have the following python programs:
* hello.py
* print_numbers.py
* sum.py
* sumN.py
* fibonacci.py
* fibonacci_sum.py

Keep them. In the next session we will upload them into github

* **You should also know the following**:
  * How to create a new project with pycharm
  * How to add new python files to a pycharm project
  * How to execute python program from pycharm
  * How to execute python programs step by step (debugging)

# Authors

* [Boni García](https://github.com/bonigarcia)

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Credits

* [Alvaro del Castillo](https://github.com/acs). He designed and created the original content of this subject. Thanks a lot :-)

# License

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Links

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)