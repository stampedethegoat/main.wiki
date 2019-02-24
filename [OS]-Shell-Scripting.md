## Variable Usage

``` sh
#! /bin/bash

AB="123" or `123`
echo $AB
echo {$AB}456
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
* `a -eq b` === 
* `a -ne b` !==
* `a -lt b` <
* `a -le b` <=
* `a -gt b` >
* `a -ge b` >=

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

## Parameters

``` sh
script.sh param1 param2 param3

$0: "script.sh"
$1: "param1"
$2: "param2"
$3: "param3"

$@: "iterable from $1-$9 that you can perform a for loop over
```

## Accepting User Input (STDIN)

``` sh
read -p "PROMPT" VARIABLE

example:
read -p "Enter a username: " USER
```