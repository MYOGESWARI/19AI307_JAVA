# Ex.No:2(E)  SMALLEST ELEMENT IN AN ARRAY

## AIM:
To write a Java program that reads an array size and elements from the user and then finds and prints the smallest element in the array.
## ALGORITHM :
1.	Start the program.
2.	Read the size of the array from the user.
3.	Declare an array of the given size.
4.	Read the array elements from the user.
5.	Initialize a variable min with the first element of the array.
6.	Traverse the array using a loop.
7.	Compare each element with min. If an element is smaller, update min.
8.	After the loop ends, print the smallest number.
9.	End the program.
	

## PROGRAM:
 ```
/*
Program to implement a Smallest Element in an Array
Developed by: M YOGESWARI
RegisterNumber:  212224040373
*/
```

## Sourcecode.java:

```
import java.util.*;
public class main
{
    public static void main(String[] args)
    {
        int n,i,j,temp=0;
        Scanner sc = new Scanner(System.in);
        n = sc.nextInt();
        int[] arr = new int[n];
        for(i=0;i<n;i++)
        {
            arr[i] = sc.nextInt();
        }
        System.out.print("Second largest element = ");
        for(i=0;i<n;i++)
        {
            for(j=i+1;j<n;j++)
            {
                if(arr[i] < arr[j])
                {
                    temp = arr[i];
                    arr[i] =arr[j];
                    arr[j] = temp;
                }
            }
        }
        System.out.print(arr[1]);
        
    }
}
```






## OUTPUT:

<img width="717" height="477" alt="439146945-bb4831f6-0934-4308-9cca-34a9c9ad3636" src="https://github.com/user-attachments/assets/4940766b-cf73-40a0-902b-dc7afdf7b755" />


## RESULT:
Thus the java program successfully reads the array size and elements from the user and correctly finds and prints the smallest number in the array.




