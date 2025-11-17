# Create Users from File Script

#!/bin/bash
echo "Enter full path to user list file"
read file

i=1
count=$(wc -l < $file)
echo "Number of users to create: $count"

while [ $i -le $count ]
do
uname=$(head -n $i $file | tail -n 1)
sudo useradd -m -s /bin/bash $uname
echo "$uname created"
i=$((i+1))
done

text

Explanation:  
- Reads usernames line by line  
- Creates user for each line  
- Uses `head` and `tail` to pick lines one at a time