
This is an exercise composing a processing pipelines from command line utilities.

# Setup

Download this zip file and extract to your chosen working directory.

[bashExamples-Gutenberg.zip](https://github.com/djna/bashExamples/files/9902466/bashExamples-Gutenberg.zip)

Open the extracted bashExamples-Gutenberg directory in VS-Code. 

<img width="252" alt="image" src="https://user-images.githubusercontent.com/4056027/199051446-7f286ebc-74c2-42f9-ae66-3e6e046f8268.png">

You should see 4 files

```

* Glass.txt, Wonder.txt and Violists.txt - these are the texts of some books from project Gutenberg
* stopwords is a list of common words found in many texts, one word per line
```

The texts were obtained by using curl commands of this form

```
    curl -sL "https://www.gutenberg.org/files/11/11-0.txt"
```

# Task

Your goal is to create a script that will list the usage count of the most used words in a given text. 
That list should exclude the mundane words listed in the file *stopwords* 

You should implement this by composing a pipeline using various command line utilities. 
We suggest breaking the task down into the following steps.

## Step 1 - Script Working With A Specified File

Write a script that prints the first argument it receives.

Extend the script to treat that argument as a filename, displaying information about the file.

You could exploit this construct

```
    filename=${1:-Wonder.txt}
```

so that your script has a default file to work with. 
What information about the file can you obtain using **ls** and **wc**?


## Step 2 - Investigate Commands

Ensure that you understand the behaviour of each of the following commands. 
Some may already be obvious to you, otherwise read the man page for the command and experiment by varying the options.

* head -n 15
* cat
* sort 
* tr '[:upper:]' '[:lower:]'
* sort -nr
* uniq -c
* grep -oE "[[a-z]\']{2,}"
* grep -Fvwf stopwords

## Step 3 - Compose the Pipeline

Extend your script to process the specified file through a pipeline composed of the above commands to produce a word usage count of this kind:

```
processing texts/Carroll/Wonder.txt
 403 alice
  98 gutenberg
  88 project
  76 queen
  71 time
  63 king
  60 turtle
  57 mock
  56 hatter
  55 gryphon
  53 rabbit
  50 head
  48 voice
  45 looked
  44 mouse
```