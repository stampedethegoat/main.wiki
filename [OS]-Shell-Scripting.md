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
* `a -eq b` a === b 
* `a -ne b` a !== b
* `a -lt b` a < b
* `a -le b` a <= b
* `a -gt b` a > b
* `a -ge b` a >= b
