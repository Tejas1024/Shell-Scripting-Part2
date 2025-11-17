# Print Even Numbers from 1 to 20

## Using for loop

#!/bin/bash
echo "Using for loop"
for (( i=2; i<=20; i=i+2 ))
do
echo $i
done

text

## Using while loop

#!/bin/bash
echo "Using while loop"
i=2
while [ $i -le 20 ]
do
echo $i
i=$((i+2))
done

text

## Using until loop

#!/bin/bash
echo "Using until loop"
i=2
until [ $i -gt 20 ]
do
echo $i
i=$((i+2))
done

text

✅ Key points:  
- `for` loops best with fixed start/stop/step  
- `while` runs while condition is true  
- `until` runs until condition becomes true