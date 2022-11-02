
# Support Bank

This exercise explores the data processing capabilities provided in the git bash environment. 
We use:

* The **grep**, **cut**, **join**, **sort** and **uniq** commands, which give us simple database-like capabilities
* The floating point arithmetic capabilities provided by **awk**. Awk is capable of far more than this, but that's another story!

## Setup

Download [Transactions2014.csv](https://github.com/djna/bashExamples/files/9916837/Transactions2014.csv)

Your task is then to implement Support Bank functionality as a set of bash scripts.
You will need to research the capabilities of the suggested commands.

## List People

This is the first step in implementing **List All**, the objective is to get the names of all the people
in the list of transactions, we'll deal with the payment values later.

First, write a script that gets a list of the people paying for the transactions. 
Use the **cut** command to select the appropriate field from the CSV file and pipe the result to **sort** and **uniq**.
You will need to skip the first line of the CSV file, you can use **tail**.

Similarly, extract a list of the people receiving money.

Now produce a consolidated list of all people referenced in the transaction list. 
One approach to consolidation is to use a subshell. 
A subshell is specified as a set of commands within parentheses, 
with the combined result being available on stdout to further processing

```
    ( myCommandOne with some arguments; myCommandTwo with some other arguments) | sort

```

Once you have a script working check that correctly handles people with only a single transaction.

## Floating Point Arithmetic

Bash has built-in integer arithmetic capabilities. We can write expressions such as

```
   (( X = $Y + 93 ))
```

You may find this StackOverflow question helpful if you want to know more:[Compound Commands](https://stackoverflow.com/questions/39199299/what-is-the-essential-difference-between-compound-command-and-normal-command-in)

However, our transaction amounts are floating point numbers so we will need to use a different
technique. 


```
myExpression="4.5 * 10 + 0.3"
awk "BEGIN { print $( echo "$myExpression" ) }"
```





