# Check and Start Service Script (nginx example)

#!/bin/bash

check_status() {
if pgrep nginx &> /dev/null
then
echo "nginx is active"
else
echo "nginx inactive, starting..."
sudo systemctl start nginx
echo "nginx is now active"
fi
}

if which nginx &> /dev/null
then
check_status
else
echo "nginx not found, installing..."
sudo apt-get install nginx -y &> /dev/null
echo "nginx installed"
check_status
fi

text

Explanation:  
- `pgrep` checks running processes  
- `which` checks if nginx installed  
- Installs and starts nginx if needed