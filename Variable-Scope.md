# Processes, Variables, Environment, Functions

## Processes

Start two bash terminals.

In one start an endless loop

```
    while true; do echo looping; sleep 5; done
```

in the other 

```
    ps -f
    echo $$
```

revealing parent and child pids.

## Scripts and Child Scope

Create simple bash script

```
   chmod u+x ./ex00-script
  ./ex00-script
  export XVAR=wibble
```
 
## Functions scope

show function changes parent variable
```
  chmod u+x ./ex01-function
  ./ex01-function
```













