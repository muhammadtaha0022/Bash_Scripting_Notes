## String Variables

* String text value ko store karti hai
* Bash me different operations perform kar sakte hain

```bash id="p4m8x2"
myVar="Hello World!"
```

---

## `${#myVar}`

* String ki total length count karta hai

```bash id="v2k9m1"
length=${#myVar}
```

---

## `${x^^}`

* Text ko uppercase me convert karta hai

```bash id="c8m3p7"
upper=${x^^}
```

---

## `${y,,}`

* Text ko lowercase me convert karta hai

```bash id="n7k2x4"
lower=${y,,}
```

---

## `${myVar/old/new}`

* String me word replace karta hai

```bash id="m1p9k5"
replace=${myVar/World/Buddy}
```

---

## `${myVar:start:length}`

* String ka specific part (slice) nikalta hai

```bash id="x3m8c1"
slice=${myVar:6:11}
```
## Taking Input from User

* `read` user se input lene ke liye use hota hai
* Input variable me store hota hai

```bash id="k2m8p4"
read name
echo $name
```

---

## `read -p`

* `-p` input se pehle message show karta hai
* User ka input variable me save hota hai

```bash id="m9x2k7"
read -p "Your name: " NAME

echo $NAME
```
    


## if-else Condition

* Condition true ho to `then` block execute hota hai
* False ho to `else` block execute hota hai

```bash id="m4k8p2"
if [ $marks -gt 40 ]
then
    echo "You are PASS"
else
    echo "You are FAIL"
fi
```



## Comparison Operators

* Conditions compare karne ke liye operators use hote hain
* Mostly `if` conditions me use hote hain

```bash id="o9k2m4"
-eq   # equal
-ne   # not equal
-gt   # greater than
-lt   # less than
-ge   # greater than or equal
-le   # less than or equal
```

---

## `-eq`

* Dono values equal hain ya nahi check karta hai

```bash id="m2k8p1"
[ 5 -eq 5 ]
```

---

## `-ne`

* Values equal nahi hain check karta hai

```bash id="x7m3k9"
[ 5 -ne 3 ]
```

---

## `-gt`

* Greater than check karta hai

```bash id="p4k1m8"
[ 10 -gt 5 ]
```

---

## `-lt`

* Less than check karta hai

```bash id="n8m2x5"
[ 2 -lt 5 ]
```

---

## `-ge`

* Greater than ya equal check karta hai

```bash id="k1m9p3"
[ 5 -ge 5 ]
```

---

## `-le`

* Less than ya equal check karta hai

```bash id="q2x8m6"
[ 3 -le 5 ]
```



## elif Statement

* Multiple conditions check karne ke liye `elif` use hota hai
* Agar first condition false ho to next condition check hoti hai

```bash id="m7k2p4"
#!/bin/bash

read -p "Enter marks: " marks

if [ $marks -ge 80 ]
then
    echo "Grade A"

elif [ $marks -ge 50 ]
then
    echo "Grade B"

else
    echo "FAIL"
fi
```
## AND Operator `&&`

* Dono conditions true hongi tab result true hoga
* Ek bhi false ho to result false hoga

```bash id="m2k9x4"
if [ 5 -gt 2 ] && [ 10 -gt 5 ]
then
    echo "TRUE"
else
    echo "FALSE"
fi
```

---

## OR Operator `||`

* Koi bhi ek condition true ho to result true hoga
* Dono false hongi tab false hoga

```bash id="p8m1k3"
if [ 5 -gt 10 ] || [ 10 -gt 5 ]
then
    echo "TRUE"
else
    echo "FALSE"
fi
```
