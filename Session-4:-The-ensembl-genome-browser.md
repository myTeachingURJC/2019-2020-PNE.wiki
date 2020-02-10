![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s4-ensemble/Cover/Cover.png)

# Session 4: The ensemble genome browser

* **Time**: 2h
* **Date**: Tuesday, Feb-11th-2020
* **Goals**:
  * 

## Contents

* [Introduction](#introduction)  
* [Architecture](#architecture)
* [Formats](#formats) 
* [Playing with Ensembl](#playing-with-ensembl)
* TODO
* [Exercises](#exercises)
* [End of the session](#end-of-the-session)
* [Author](#author)
* [Credits](#credits)
* [License](#license) 

## Introduction

[ensembl.org](http://www.ensembl.org/index.html) is one of several well known **genome browsers** for the retrieval of **genomic information**. It can be directly used from the **web page**. But, It can also be used by accessing directly to its **databases** by means of a [Rest API](https://github.com/Ensembl/ensembl-rest/wiki)

![](https://github.com/myTeachingURJC/2018-19-PNE/raw/master/wiki/s03-s04_tools/p0-03.png)

You can find **more information** in the [Ensambl wikipedia page](https://en.wikipedia.org/wiki/Ensembl_genome_database_project)

As **BIO-specialists**, you should be able to use the databases and understand the underlying concepts: genome, DNA, bases and so on. Concepts that computer scientists and Electronic Engineers are not familiar with

As **Engineers**, you should understand the **technology behind these databases**: the networks, the **internet architecture**, the **protocols**, the **formats**... and how to create **applications** that can access this databases. This is what this subject, the **Programming in Network Environments**, is about

## Architecture

This is a drawing of the main ideas of the architecture we are using in this subject

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s4-ensemble/architecture-01.png)

We have the **Ensembl database**, that is located anywhere on the internet. It has a lot of information about the **vertebrates gnome**. There is also a **server** that is capable of accessing to this huge** database** and give the information to us. On one hand, any user can access this database using the browser. In this case the server is showing web pages. On then other hand, the server can also give that information to **other apps** on the internet (not users)

We will learn how to create **python clients** capable of accessing to this information. We will also learn how to create **python apps** that are both a **client** and a **server**. On one side they offer a service to both users/apps. On the other side they are client that ask for information to the **Ensembl** database, process it and return it to the user/app

We have to learn the **terminology** and all the **protocols**, **data formats** and **APIs** for implementing it in our **python apps** 

## Formats

The information located in the databases is available in **different formats**. The most important are:

* [FASTA](https://en.wikipedia.org/wiki/FASTA_format): for representing either **nucleotide** sequences or **peptide** sequences. This is a format used in **Bioinformatics** applications
* [JSON](https://en.wikipedia.org/wiki/JSON): Generic format for representing any **data object**
* [XML](https://en.wikipedia.org/wiki/XML): is a **markup language** that defines a set of rules for encoding documents in a format that is both human-readable and machine-readable

As Engineers we should **understand that formats**, and to be able to **create programs** for **reading** data in those formats, and to **write** information with them

## Playing with Ensembl

Just to **get familiar** with the **Ensembl web page**, Let's play a little bit using the **browser**

* Enter into the [ensembl.org](http://www.ensembl.org/index.html) web page
* Let's have a look of all the species available in the database. Click on **View full list of all Ensembl species**

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s4-ensemble/ensembl-01.png)

* There appear a list of all the species. Write **human** on the right for shortening the list, and then click on the **human link**

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s4-ensemble/ensembl-02.png)

* The page of the **human gnome** is shown in the browser. Let's have a look at the Human karyotype. Click on the **view karyotype** optcion

![](https://github.com/myTeachingURJC/2019-2020-PNE/raw/master/s4-ensemble/ensembl-03.png)

### TODO

* Go to the [Chromosome](https://en.wikipedia.org/wiki/Chromosome) page in wikipedia. Find the link to the human chromosome 10 and enter into its page
* Have a look to the right. can you find the link of the Chromosome 10 in Ensamb? Enter into it and play (5 minutos)
* From the chromosome 10 Wikipedia page: find the FRAT1 gene. Enter into the page
* FRAT1 page: Can you find the link to the Ensambl database? Enter into it
* Let's download the data of the FRAT1 gene. Click on the Export data (on the left)
* Then click on next. Select the text format (for example)
* You will see the FRAT1 gene in FASTA format in the browser
* LEt's save that information into a file. Go back and right click on the text link. Click on **save link as**. Save the file as FRAT1.txt
* Go to your computer local file manager and open the file 
* Congrats! You've downloaded your fist gene sequence! :-)

## Exercises

TODO

### Exercise 1

* **Filename**: Session-02/fibonacci.py
* **Description**: 
* The output should be like this:

## END of the session

The session is finished. Make sure, during this week, that everything in this list is checked!

TODO

* [ ] You have all the items of the session 1 checked!
* [ ] Your working repo contains the Session-01 Folder with the following files:
  * [ ] count.py
  * [ ] sum20.py
* [ ] Your working repo contains the Session-02 Folder with the following files:
  * [ ] sumN.py
  * [ ] fibonacci.py (Exercise 1)
  * [ ] fiboN.py (Exercise 2)
  * [ ] fibo-sumN.py (Exercise 3)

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