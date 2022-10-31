
# Scripts and Streams

Exploring scripts and their default input and output streams.

# Commands and History

Demonstrate loop and show that in history it is consolidated to single line.
Non-trivial commands best captured in a script.

```
   while true
   do
      echo "$(date) hello"
      sleep 5
   done
```

Show that !n can be used to rerun a command.

# File permissions

Show that cd takes us to home.

ls -ad .* to see the dot files.

File permissions, including executable

# Script

Shebang, chmod 755 (VS Studio seems to detect automatically)

```
    #!/bin/bash

    search=${1}

    grep ${search} *.txt

```

Can use above version to show glob expansion and empty string

```
    #!/bin/bash

    search=${1:-Alice}

    grep "${search}" *.txt

```

# Streams

Grep and pipe through less.

Use set -x and redirect to file to show stdout and stderr
