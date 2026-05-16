## Popular Shell Types

* **sh** → basic Unix shell
* **bash** → most popular Linux shell
* **csh** → C language style shell
* **tcsh** → improved C shell
* **ksh** → enterprise scripting shell
* **zsh** → advanced customizable shell
* **fish** → beginner friendly shell
## echo $0

Current shell name show karta hai.

```bash
echo $0
```


## how to chek kia other shels kam kra ga 
- using 
  -  cat /etc/shells 
  -  sa pata kr sak ta ha 


## Shell Script

* Shell script consist of set of commands to perform a task
* All the commands execute sequentially
* Some task like file manipulation , Program execution , User interaction, Automation of task can be done

## First Script Shebang

* Shebang script ko batata hai kaunsi shell use karni hai
* Bash script run karne ke liye `/bin/bash` use hota hai

```bash id="p1q8aa"
# !/bin/bash
echo "hey buddy"
```


## Shell Script Basics

* `touch 01_basic.sh`

  * `.sh` extension zaroori nahi hai
  * lekin recommended hai because most people use it

---

## How to Execute Script

* First check if script has execute permission

  * `ls -ltr`

---

## Run Script Without Permission

* `bash 01_basic.sh`

---

## Run Script With Permission

* `chmod +x file`
* `./file`

  * `.` means current location

---

## Run Script From Other Location

* `/home/file`


## echo command

* Output screen par text show karta hai

```bash
echo "Hello World"
```

---

## Single Line Comment

* Line ko ignore karta hai execution me

```bash
# this is a comment
```

---

## Multiline Comment

* Multiple lines ko ignore karne ke liye use hota hai

```bash
: '
This is line 1
This is line 2
This is line 3
'
```
```

<<comment
this is my comment
comment
```


## Variables in Bash

* Variable data store karta hai use karne ke liye

```bash id="v1x9aa"
name="Taha"
```

---

## What is `$` mean

* `$` variable ki value print karta hai

```bash id="v9k2bb"
echo $name
```

👉 Output:

```id="o2m1cc"
Taha
```

---

## Simple Rule

* `name="Ali"` → variable store
* `$name` → variable value print


## Variable (Store Command Output)

* Variable command ka output store karta hai
* `$()` command ko run karke result variable me store karta hai
* `$` variable ki value print karta hai

```bash
hostname=$(hostname)
echo "name of this machine $hostname"
```


## Readonly Variable

* Readonly variable ko change ya reassign nahi kar sakte

```bash id="r1x9k2"
readonly name="Taha"
echo $name
```



## Array

* Array multiple values store karta hai ek variable me
* Index se ya all values ek sath access ki ja sakti hain

```bash id="m8k2p9"
names=("Ali" "Ahmed" "Sara")

echo ${names[0]}   # first value
echo ${names[1]}   # second value
echo ${names[2]}   # third value

echo ${names[@]}   # all values
echo ${names[*]}   # all values (same output)
```
## Array Length (Number of Elements)

* Array me total elements count karne ke liye `#` use hota hai
* `${#array[@]}` se number of items milte hain

```bash id="n2k8x1"
names=("Ali" "Ahmed" "Sara")

echo ${#names[@]}
```


## Get Specific Values from Array

* Array slicing se specific part of array get hota hai
* `start index` aur `length` use hoti hai

```bash id="s9k2m1"
myArray=("Ali" "Ahmed" "Sara" "Zain" "Usman")

echo "${myArray[@]:1}"     # index 1 se end tak
echo "${myArray[@]:1:2}"   # index 1 se 2 values
```


## Array slicing: `echo "${myArray[@]:2:5}"`

* `2` → starting index (jahan se start karna hai)
* `5` → number of elements (kitni values leni hain)

```bash id="k2m9x7"
myArray=("Ali" "Ahmed" "Sara" "Zain" "Usman" "Bilal")

echo "${myArray[@]:2:5}"
```

👉 Meaning:

* index `2` = "Sara" se start
* next `5` values take karega (agar available hon)

---

## Simple Rule

* `${array[@]:start:count}`
* `start` = kahan se start
* `count` = kitni values leni hain



## Update Array

* Array me new values add karne ke liye `+=` use hota hai
* Ye existing array ke end me values add karta hai

```bash id="a7k3m2"
myArray=(1 2 3)

myArray+=(5 6 8)

echo ${myArray[@]}
```
## Associative Array (Key-Value Array)

* Associative array me **key-value pairs** store hote hain
* `declare -A` use hota hai
* Values key ke through access hoti hain

```bash id="k8m2p1"
declare -A myArray

myArray=( [name]="Paul" [age]=20 )

echo "${myArray[name]}"
echo "${myArray[age]}"
```



## `declare -A`

* `-A` associative array banata hai
* Isme data key-value pair me store hota hai

```bash id="a2k8m4"
declare -A myArray
```

---

## `declare`

* Variables define karne ke liye use hota hai
* Variable ka type set karta hai

```bash id="d8m2p7"
declare name="Ali"
```

---


## Array (Associative)

* Multiple key-value pairs store karta hai
* Data ko label ke sath save karta hai

```bash id="m3n8c5"
echo "${myArray[name]}"
```
