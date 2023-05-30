`n = int(input().strip())`

`if n%2==0 and (n in range(2,6) or n>20 ):`
    `print("Not Weird")`
`elif n%2==0 and (n in range(6,20)):`
    `print("Weird")`
`elif n%2==1:`
    `print("Weird")`
    

`# n = int(input().strip())  sætter et vilkårligt tal som input`
`# n%2==0 kigger på om tallet er lige`
`# n%2==1 kigger på om tallet er ulige`