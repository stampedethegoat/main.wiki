## Variable Usage

``` sh
#! /bin/bash

ABC="123" or `123`
echo $ABC
echo {$ABC}456
```

#### Local Variables
`local DEF=456`
* Can only be accessed within the function
* Only functions can have local variables
* Best practice to keep variables local in functions

## If statement

``` sh
if [ condition ]; then
  command 1
elif [ condition-2 ]; then
  command 2
else 
  command n 
fi
```

## For Loop

``` sh
for ITEM in ITERABLE_1 ITERABLE_N;
do
  command 1
  command 2
  command n
done
```
## Functions

``` sh
#! /bin/bash
hello() {
  for NAME in $@
  do
    echo "Hello $NAME"
  done
  goodbye
}

goodbye() {
  echo "goodbye now!"
}

hello Jason Dan Ryan
```

## Parameters

``` sh
script.sh param1 param2 param3

$0: "script.sh"
$1: "param1"
$2: "param2"
$3: "param3"

$@: "iterable from $1-$9 that you can perform a for loop over
$?: "contains the return code of the previously executed command"
```

## Tests

```
[ -OPTION FILE_PATH|STRING ]
```

#### File Operators
* `-e` exists
* `-s` exists && is not empty
* `-f` exists && is a regular file
* `-r` readable
* `-w` writable
* `-x` executable
* `-d` a directory

#### String Operators
* `-z` !string
* `-n` string
* `STR1 != STR2`
* `STR1 == STR2`

#### Arithmetic Operators
* `"$a" -eq "$b"` === 
* `"$a" -ne "$b"` !==
* `"$a" -lt "$b"` <
* `"$a" -le "$b"` <=
* `"$a" -gt "$b"` >
* `"$a" -ge "$b"` >=

## Accepting User Input (STDIN)

``` sh
read -p "PROMPT" VARIABLE

example:
read -p "Enter a username: " USER
```

## Exit Status / Return Code
* 0 = success
* 1 - 255 = error
* $? contains the exit status
* A && B -- execute B only if A is TRUE
* A || B -- execute B only if A is not TRUE


## Ping
* `-c COUNT` 
* `-w WAITTIME` 

## Shell Script Order and Checklist
1. #! /bin/bash
2. Comments / File Headers
3. Global Variables
4. Functions (use local variables)
5. Main Content
6. Exit with an Exit Status (exit <STATUS> at various exit points)

