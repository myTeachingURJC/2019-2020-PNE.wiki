![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s6-OOP/Cover/Cover.png)

# Session 6: Object Oriented Programming

* **Time**: 2h
* **Date**: Tuesday, Feb-18th-2020
* **Goals**:
  * 

## Contents

* [Introduction](#introduction)  
* TODO
* [Exercises](#exercises)
  * [Exercise 1](#exercise-1)  
* [End of the session](#end-of-the-session)
* [Author](#author)
* [Credits](#credits)
* [License](#license) 

## Introduction

All the python programs that you have developed so far use the **classical paradigm** of the [procedural programming](https://en.wikipedia.org/wiki/Procedural_programming). The main idea is to use **functions** that can be called at any point during the program's execution

The problem you have to solve is divided into smaller parts, implemented  using **functions**, **data structures** and **variables** 

On the contrary, the [object oriented paradigm](https://en.wikipedia.org/wiki/Object-oriented_programming) tries to model the problems by means of defining **objects** that interact between them. Each object has **attributes** and **methods**. The main advantages are the **encapsulation** and the **reusability** of the code

## TODO



## Exercises

Let's practice with the ensembl database. Create the **Session-04 folder** in your working repository. Store all the files create during this session (exercises and sequences)

### Exercise 1

Get from the **Ensembl database** the following sequences of the given **Genes**:

* **RNU6_269P** gene, from Chromose 16 of the Human gnome
  * **Filename**: Session-04/RNU6_269P.txt 
* **FRAT1**. Chromosome 10. Human Gnome
  * **Filename**: Session-04/FRAT1.txt
* **U5**. Clown anemonefish
  * **Filename**: Session-04/U5.txt
* **ADA**. Human Gnome. In which Chromosome is found?
  * **Filename**: Session-04/ADA.txt
* **FXN**. Cat Gnome. In which Chromosome is found?
  * **Filename**: Session-04/FXN.txt

### Exercise 2

From now on, we will use the **module Path** from the [Pathlib library](https://docs.python.org/3/library/pathlib.html) for accessing the files. This is a very **simple** and **modern** way of working with files and paths

* **Filename**: Session-04/print_file.py
* **Description**: This program just opens a text file (for example a dna file) and prints the contents on the console. The goal is to **get familiar** with the **Path module**. This exercise is already solve for your. Just try it and make sure you understand it. No error control is implemented yet

```python3
from pathlib import Path

# -- Constant with the new of the file to open
FILENAME = "RNU6_269P.txt"

# -- Open and read the file
file_contents = Path(FILENAME).read_text()

# -- Print the contents on the console
print(file_contents)
```

## END of the session

The session is finished. Make sure, during this week, that everything in this list is checked!

* [ ] You have all the items of the session 3 checked!
* [ ] Your working repo contains the **Session-04 Folder** with the following files:
  * [ ] RNU6_269P.txt
  * [ ] FRAT1.txt
  * [ ] U5.txt
  * [ ] ADA.txt
  * [ ] FXN.txt
  * [ ] print_file.py
  * [ ] head.py 
  * [ ] body.py
  * [ ] sequence.py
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