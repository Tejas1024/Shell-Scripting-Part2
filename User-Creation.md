# User Creation Script (Repeated Input)

#!/bin/bash
echo "Press 1 to create user, 0 to exit"
read ans
while [ $ans -eq 1 ]
do
echo "Enter new username"
read uname

if cat /etc/passwd | grep -q "$uname"
then
echo "User already exists"
else
sudo useradd -m -s /bin/bash $uname
echo "User $uname created"
fi

echo "Continue? 1 to continue, 0 to exit"
read ans
done

echo "User creation complete"

text

Explanation:  
- Loops until user exits  
- Checks for existing username  
- Creates user with home directory and bash shell