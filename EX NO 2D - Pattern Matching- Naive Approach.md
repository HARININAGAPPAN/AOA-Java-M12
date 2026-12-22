# **EX 2D – Pattern Matching using Naive Approach**
## **Program:**

```java
/*
Program to implement Naive Pattern Matching
Developed by: HARINI N
Register Number: 212223040057
*/

import java.util.Scanner;

public class NaivePatternSearch {

    static void search(String text, String pattern){
        int n = text.length();
        int m = pattern.length();

        for(int i = 0; i <= n - m; i++){
            int j;
            for(j = 0; j < m; j++){
                if(text.charAt(i + j) != pattern.charAt(j)){
                    break;
                }
            }
            if(j == m){
                System.out.println("Pattern found at index " + i);
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String text = scanner.nextLine();
        String pattern = scanner.nextLine();

        search(text, pattern);

        scanner.close();
    }
}
```

---

## **Output:**

<img width="1183" height="304" alt="image" src="https://github.com/user-attachments/assets/c4a3cdcc-80fb-43b0-a41e-1050bc74351c" />


---

## **Result:**

The program for **Naive Pattern Matching** was successfully executed, and the expected output was obtained.
