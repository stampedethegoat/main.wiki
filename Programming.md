## Shell Scripting
<details>
  <summary>Variables</summary>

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

</details>

<details>
  <summary>If/Case Statements</summary>

## If Statements

``` sh
if [ condition ]; then
  command 1
elif [ condition-2 ]; then
  command 2
else 
  command n 
fi
```

## Case Statement

``` sh
case "$A" in 
  [Ss]tart)
    echo "Script Started"
    ;; 
  [Ss]top)
    echo "Script Stopped"
    ;;
  *)
    echo "Please enter start or stop"
    ;;
esac
```
</details>


<details>
  <summary>Functions</summary>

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
Note: if you don't want $1..$N to be in $@, simply use the shift command

$?: "contains the return code of the previously executed command"
```
</details>

<details>
  <summary>Loops</summary>

## For Loop

``` sh
for ITEM in ITERABLE_1 ITERABLE_N;
do
  command 1
  command 2
  command n
done
```

## While Loop

``` sh
while [ $condition -le 5 ]
do
  command 1
  command 2
  ((condition++))
done
```

``` sh
while true
do
  read -p "1: Show disk usage. 2: Show uptime. " CHOICE
  case "$CHOICE" in
    1) 
       df -h
       ;;
    2)
       uptime
       ;;
    *)
       break
       ;;
  esac
done
```
</details>

<details>
  <summary>Accepting User Input</summary>

## Accepting User Input (STDIN)

``` sh
read -p "Enter a username: " USER
```

``` sh
while [ "$CORRECT" != "y" ]
do
  read -p "Enter your name: " NAME
  read -p "Is ${NAME} correct? " CORRECT
done
```

#### Reading a file Line by Line
``` sh
LINE_NUM=1
while read LINE
do
  echo "${LINE_NUM}: ${LINE}"
  ((LINE_NUM++))
done < etc/fstab

``` sh
grep "abc" /etc/fstab | while read LINE
do
  echo "abc: ${LINE}
done
```
</details>

<details>
  <summary>Test Operators & Status Codes</summary>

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

## Exit Status / Return Code
* 0 = success
* 1 - 255 = error
* $? contains the exit status
* A && B -- execute B only if A is TRUE
* A || B -- execute B only if A is not TRUE

</details>

<details>
  <summary>Wildcards</summary>

## Wildcards
* \* - matches 0+ characters `a*.txt` ==> `abcdef.txt`
* ? - matches 1 character `a?.txt` ==> `ab.txt`
* \ - escape character. Use if you want to match a wildcard character. `*\?`
* [] - Matches any of the characters included between the brackets. Matches 1 character. 

`[aeiou]`, `[!aeiou]`, `[a-g]`, `[3-6]`

```
* [[:digit:]] - 0-9
* [[:lower:]] - a-z
* [[:upper:]] - A-Z
* [[:alpha:]] - a-z A-Z
* [[:alnum:]] - a-z A-Z 0-9 
* [[:space:]] - \n \t \s
```
</details>

<details>
  <summary>Logging & Debugging</summary>

## Logging
* Logs are the who, what, when, where, and why.
* Output may scroll off the screen
* Script may run unattended (via cron, etc)

#### Syslog
* Syslog standard uses **facilities** and **severities** to categorize messages
  * Facilities - kern, user, mail, daemon, auth, local0, local7
  * Severities - emerg, alert, crit, err, warning, notice, info, debug
* Log file locations are configurable: `/var/log/messages`, `/var/log/syslog`

#### Logging with `logger`
* By default creates `user.notice` messages

``` sh
logger -t <TAG> -p <FACILITY.SEVERITY> "Message"
logger -t myscript -p local0.debug "Message"

logger -i -s -t myscript "Message" (-i includes PID, -s displays on Screen)
```  

## Debugging
* -x Prints commands as they execute
    * Called an x-trace, tracing, or print debugging
    * set +x to turn off debugging inside scripts
* -e Exits on error
* -v Prints entire code when script is executed
* Can be combined like this `#! /bin/bash -xev`

#### PS4
* Controls what is displayed before a line when using the `-x` option
* The default value is `+`
* Variables: `$BASH_SOURCE`, `$LINENO`, `$FUNCNAME[n]`
</details>

<details>
  <summary>Other</summary>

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

## Summary
* Use shell scripts to automate repetitive work
* Shell scripts can be shortcuts -- you don't have to remember everything.

</details>