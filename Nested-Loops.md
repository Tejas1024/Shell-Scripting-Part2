# Nested Loop Execution Example

Script:
#!/bin/bash
for i in 1 2 3
do
for j in a b c
do
echo "Outer loop $i, Inner loop $j"
done
done

text

Output explanation:

For i=1:  
Outer loop 1, Inner loop a  
Outer loop 1, Inner loop b  
Outer loop 1, Inner loop c  

For i=2:  
Outer loop 2, Inner loop a  
Outer loop 2, Inner loop b  
Outer loop 2, Inner loop c  

For i=3:  
Outer loop 3, Inner loop a  
Outer loop 3, Inner loop b  
Outer loop 3, Inner loop c  

✅ Confirms that inner loop runs fully for each fixed outer loop value.