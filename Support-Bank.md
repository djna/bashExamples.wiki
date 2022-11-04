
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
**awk** is a powerful tool for text and numeric processing, it includes regular expression string matching.
Its name derives from the initials of its authors, the K being Kernigan one of the originators of the C language.
**awk**would be sufficient to build all of the Support Bank functionality, however that's not the subject of this exercise, 
we are focussing on building pipelines of simple commands.

You can use a tiny subset of **awk** capabilities to perform some floating point arithmetic.

Try this:

```
    myExpression="4.5 * 10 + 0.3"
    awk "BEGIN { print $( echo "$myExpression" ) }"
```

Bonus question: predict what happens if you omit the double quotes in either line.

For our purposes, if we can create a string containing a calculation we want to perform, then the awk example above will execute it.

Our challenge then is so create such strings. Break this problem down into the following steps 
(there is more detail in the sections below):

* Find credit transactions for a chosen person
* Extract the amount field 
* Build an addition expression suitable for passing to awk, this style: "4.5 + 1.9 + 19.4"
* Use awk to evaluate the expression
* Repeat the for debit transactions for a person
* Compute the balance for the person
* Handle the special where a person has no transactions, creating a string such as "0"

## Preparation - Understand join

If we were using a database we might use a SQL JOIN to combine people and transactions.  
bash provides a text-based **join** with similar capabilities.

Study **join**, here is one reference: [join tutorial](https://shapeshed.com/unix-join/)
 
Note that some utilities such as **join** and **diff** expect to process files rather than simply work on
a pipeline stream. So, if the data we want to join is coming from two streams then we might think of
saving the data to separate files and then joining them, not forgetting to remove the files when we've finished.

```
    myPipeOne > fileOne
    myPipeTwo > fileTwo
    join fileOne fileTwo
    rm fileOne fileTwo
```

While this would work, it's quite a lot of effort. Fortunately bash has a short cut

```
   join <(myPipeOne) <(myPipeTwo)
```

this is much more convenient. 
Note that some special temporary files are being created by this approach, but we rarely notice that's happening.

## Matching Transactions and People

We want to get a lists of amounts for each person's credits and debits. 
As a first step, use join to match up the list of people obtained earlier with their credit transactions.
You will need to sort the transactions.

Next, rather than do this for every person, do it for a chosen person, and use join options to select only the amount field

```
    chosen="Dave"
    join ...some arguments... <(echo $chosen) <( ... sorted transactions ... )
```

The result should be a simple list, this is the one I see for "Rob S"

```
7.8
3
1.07
2.67
8.86
3.61
11.47
1.95
```

## Convert List to Arithmetic Expression

You can now pipe that list to the command **paste** which, with the correct arguments will produce a expression like this

```
7.8+3+1.07+2.67+8.86+3.61+11.47+1.95
```

## Evaluate the expression using awk

You've now got all the pieces, so you should be able to assemble something to compute the total of credits for a specified person.

Repeat this to also compute the sum of the debits. We recommend doing this separately even though in principle we could
intermingle credits and debits it gets a little tricky in some edge cases; it is simplest to perform only additions of positive numbers.

Finally write another awk-able expression to compute the balance.

You should notice that most of what you developed so far has been in the form of pipelines, 
there are no loops, or conditionals (no ifs) and indeed very few variables! Bash is a complete programming
and in the next couple of steps you can exploit some of these capabilities.

## Iterate for all People

In this first example, you can see a while loop, delimited with **do** and **done**.
You can extend the code you have written so far in the following style to repeat your balance calculation for each person in turn

```
   ./getPeople | while read name  
   do 
        ... script to compute balance for $name ...
   done

``` 

# The command line application

We can go a step further and build out command-line application.
Here's a skeleton of a possible implementation. 
Note that it uses **while**, **break**, **read**, **case** and **if**. You may need to study each of these constructs.

```
function prompt(){
    echo "Quit, or List All, or List account: "
}

prompt

# read from command line, first word goes into command, any remainder into arguments
while read command arguments
do
    
    case "$command" in
        "List")
            if [[ "$arguments" == "All" ]]; then
                # call a script to list all users and their balances
            else
                # call script to display info for one person with "$arguments", which specifies the person
            fi
        ;;
        "Quit")
            # exit the while loop
            break
        ;;
        *)
           echo "$command not understood"
        ;;
    esac 

    prompt
done

```

Adjust the skeleton to call your implementations of the List commands.


