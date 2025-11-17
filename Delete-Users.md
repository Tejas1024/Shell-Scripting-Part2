#!/bin/bash
echo "This script deletes all users except sudo and system users"

users=$(cat /etc/passwd | cut -d: -f1)
gusers=$(getent group sudo | cut -d: -f4 | tr ',' '\n')

for u in $users
do
uid=$(id -u $u)

if [ $uid -ge 1000 ] && [ $uid -lt 60000 ]
then
if grep -q $u <<< "$gusers"
then
echo "This user is sudo user → $u"
else
echo "Deleting the user $u"
# sudo userdel -r $u # Uncomment only after verification
fi
fi
done

text

Explanation:  
- Normal users have UID ≥ 1000  
- Sudo group members are protected from deletion  
- User deletion command commented for safety  
- Use echo first to verify before uncommenting userdel

