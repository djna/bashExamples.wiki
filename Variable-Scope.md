# Variables, Environment, Processes, Functions

## Permissions, parent/child variables

```
Show process id
/bin/ps has setuid
${$}
$(ps -ef | grep $$)
child process 
env
child separate scope
```

```
   print $$
   print ${$}
   ps -ef 
   ps -ef | grep $$
   which ps
   ls -l $(which ps)
   zsh
   ps -ef | grep $$
   X=mystring
   print $X
   print ${X}
   print ${X:u}
   ls
   zsh
   history
   print $X
   history
```

## Functions scope

show function changes parent variable
```
  chmod u+x ./ex01-function
  ./ex01-function
```
Then add local

## fpath

Introduce arrays

```
  myarray=(x y z)
  print $#myarray
  print $myarray[0]
  print $myarray[1]
  for i in $myarray\ndo\necho $i\ndone
  print -l $myarray
  print -l "$myarray"
  print -l $@myarray
```

examine ex02, fpath array

expansion qualifiers in more detail

```
    echo *q*
    echo *q*(N)
    echo **/*(.N)
    echo **/*(/N)
    echo **/*(.N:P)
    echo **/*(.N:t)
    mylist=(**/*(.N:P))
    print -l $mylist
```











