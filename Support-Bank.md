
# Support Bank

This exercise explores the data processing capabilities provided in the git bash environment. 
We use:

* The **grep**, **cut**, **join**, **sort** and **uniq** commands, which give us simple database-like capabilities
* The floating point arithmetic capabilities provided by **awk**

## Setup

Download [Transactions2014.csv](https://github.com/djna/bashExamples/files/9916837/Transactions2014.csv)

Your task is then to implement Support Bank functionality as a set of bash scripts.
You will need to research the capabilities of the suggested commands.

## List People

This is the first step in implementing **List All**, the objective is to get the names of all the people
in the list of transactions, we'll deal with the payment values later.

First, get a list of the people paying for the transactions. 
Use the **cut** command to select the appropriate field and pipe the result to **sort** and **uniq**.
You will need to skip the first line of the CSV file, you can use **tail**.

Similarly, extract a list of the people receiving money.

Now produce a consolidated list of all people referenced in the transaction list. 
Check that your script correctly handles people with only a single transaction.

## Floating Point Arithmmetic





