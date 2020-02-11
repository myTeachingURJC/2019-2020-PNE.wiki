![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s5-Practice-0/Cover/Cover.png)

# Session 5: Practice 0

* **Time**: 2h
* **Date**: Wednesday, Feb-12th-2020
* **Goals**:
  * Practicing with real dna sequences downloaded from the Ensembl database

## Contents

* [Introduction](#introduction)   
* TODO
* [Exercises](#exercises)
* [End of the session](#end-of-the-session)
* [Author](#author)
* [Credits](#credits)
* [License](#license) 

## Introduction

The goal of this practice is to create a **library of functions** for working with **DNA sequences**. We will call this initial library as **SEQ0**

These are all the functions that should be **implemented**. They all will be stored in the file **Seq0.py**

|  Function name  | Parameters  | Return value | Description |
|-----------------|-------------|--------------|--------------|
| **Seq_ping()**     |   none      | none         | Test function. It just prints the "OK" message on the console  |
|  **Seq_read_FASTA**(filename) | filename: string |  String | Open a DNA file in FASTA format and return the sequence as a string (It should only contains the characters 'A', 'T', 'G' or 'C |
| **Seq_count_base**(Seq, base) |  Seq:String; base: character | Integer | Calculate the number of the given base in the Sequence |
| **Seq_count**(Seq) | Seq: String | A dicctionary | Calculate the number of all the bases in the sequence. A dicctionary with the results is returned. The keys are the bases and the values their number |
| **Seq_len**(Seq) | Seq: String | integer | Calculate the total number of bases in the sequence |
| **Seq_reverse**(Seq) | Seq: String | String | Return the reverse sequence  |
| **Seq_complement**(Seq) | Seq: String | String | Return the complement sequence |


## Main program and functions in separated files

TODO

## Exercises

count_a(string): Number of As and the percentage of As in the sequence
count_b(string): The same
Generalize: count(base, string)



### Exercise 1


### Exercise 2

* **Filename**: Session-04/print_file.py
* **Description**: This program just opens a text file (for example a dna file) and prints the contents on the console. The goal is to **get familiar** with the **Path module**. This exercise is already solve for your. Just try it and make sure you understand it. No error control is implemented yet

 
### Exercise 3


* **Filename**: Session-04/head.py
* **Desription**: Write a python program that opens the file **RNU6_269P.txt** and prints only its head
* **Considerations**: 
  * Do not check for error when opening the file
  * Open the file using the module **Path**, imported from **pathlib**
  * The split method is very very useful. Try it and learn about it
  * The character used for separating the lines is '\n'

## END of the session

The session is finished. Make sure, during this week, that everything in this list is checked!

* [ ] You have all the items of the session 4 checked!
* [ ] Your working repo contains the **P0 Folder** with the following files:
  * [ ] TODO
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