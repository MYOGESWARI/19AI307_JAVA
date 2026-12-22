# Ex.No:1(C) CONTROL STATEMENTS

## AIM:
To develop a Java program to check given number is zero or not.

## ALGORITHM :
1.	Start the program.
2.	Declare an integer variable 'num'
3.	Create a Scanner object 'sc' to read input from the user
4.	Read an integer input from the user and store it in 'num'
5.	Check if 'num' is equal to 0:
a.	If true, print "Given number is Zero"
b.	If false, print 'num' followed by " is Non-Zero"
6.	End





## PROGRAM:
 ```
/*
Program to implement a class & objects using Java
Developed by: 
RegisterNumber:  
*/
```

## Sourcecode.java:

```

import java.util.*;
public class TrianglePattern
{
    public static void main(String args[])
    {
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();
        for (int i = 1; i <= n; i++) 
        {         
            for (int j = 1; j <= i; j++) 
            {      
                System.out.print("* ");
            }
            System.out.println();              
        }
    }
}
```

## OUTPUT:

<img width="399" height="395" alt="730742014-82aeffe9-4775-4a84-a440-753d9d582b88" src="https://github.com/user-attachments/assets/30a5049d-768f-4e2a-908c-62d06eca5b0e" />


## RESULT:
Thus, the Java program to check given number is zero or not was created successfully.

