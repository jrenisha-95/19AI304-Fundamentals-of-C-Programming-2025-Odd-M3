# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>

int main(void) {
    unsigned long long decimal;

    printf("Enter a non-negative decimal integer: ");
    if (scanf("%llu", &decimal) != 1) {
        printf("Invalid input. Please enter a non-negative whole number.\n");
        return 1;
    }

    if (decimal == 0) {
        printf("Binary: 0\n");
        return 0;
    }

    int started = 0;
    printf("Binary: ");
    for (int shift = 63; shift >= 0; shift--) {
        int bit = (int)((decimal >> shift) & 1ULL);
        if (bit == 1) {
            started = 1;
        }
        if (started) {
            printf("%d", bit);
        }
    }
    printf("\n");

    return 0;
}
# Output:
<img width="525" height="125" alt="Screenshot 2026-12-26 065022" src="https://github.com/user-attachments/assets/db21fd4f-6baf-4f0d-8a98-afdf69993cdb" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:
#include <stdio.h>

#define MAX_SIZE 100

int main(void) {
    int rows, cols;
    int matrix[MAX_SIZE][MAX_SIZE];

    printf("Enter number of rows and columns (1 to %d): ", MAX_SIZE);
    if (scanf("%d %d", &rows, &cols) != 2 ||
        rows <= 0 || rows > MAX_SIZE ||
        cols <= 0 || cols > MAX_SIZE) {
        printf("Invalid dimensions. Enter two integers between 1 and %d.\n", MAX_SIZE);
        return 1;
    }

    printf("Enter the %d x %d matrix elements:\n", rows, cols);
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (scanf("%d", &matrix[i][j]) != 1) {
                printf("Invalid matrix element.\n");
                return 1;
            }
        }
    }

    int found = 0;

    for (int i = 0; i < rows; i++) {
        int rowMin = matrix[i][0];
        for (int j = 1; j < cols; j++) {
            if (matrix[i][j] < rowMin) {
                rowMin = matrix[i][j];
            }
        }

        for (int j = 0; j < cols; j++) {
            if (matrix[i][j] == rowMin) {
                int isColMax = 1;
                for (int k = 0; k < rows; k++) {
                    if (matrix[k][j] > rowMin) {
                        isColMax = 0;
                        break;
                    }
                }

                if (isColMax) {
                    printf("Saddle point %d found at row %d, column %d (0-based: [%d][%d])\n",
                           rowMin, i + 1, j + 1, i, j);
                    found = 1;
                }
            }
        }
    }

    if (!found) {
        printf("No saddle point exists in the matrix.\n");
    }

    return 0;
}

# Output:
<img width="715" height="213" alt="Screenshot 2026-12-26 070016" src="https://github.com/user-attachments/assets/49b2847b-728b-46fe-ba2c-07e91e9c80b6" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:
#include <stdio.h>
#include <string.h>

#define MAX_LEN 256

int main(void) {
    char str[MAX_LEN];

    printf("Enter a string: ");
    if (fgets(str, sizeof(str), stdin) == NULL) {
        printf("Failed to read input.\n");
        return 1;
    }

    size_t len = strcspn(str, "\n");
    str[len] = '\0';

    size_t left = 0;
    size_t right = (len > 0) ? len - 1 : 0;

    while (left < right) {
        char temp = str[left];
        str[left] = str[right];
        str[right] = temp;
        left++;
        right--;
    }

    printf("Reversed string: %s\n", str);

    return 0;
}
# Output:
<img width="425" height="147" alt="Screenshot 2026-12-26 065851" src="https://github.com/user-attachments/assets/a52b7fdf-e7d3-484f-a32d-c98f4804674e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
# Output:
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:
#include <stdio.h>
#include <string.h>

#define MAX_LEN 512
#define MAX_WORDS 128

int main(void) {
    char input[MAX_LEN];
    char *unique[MAX_WORDS];
    int uniqueCount = 0;

    printf("Enter a string: ");
    if (fgets(input, sizeof(input), stdin) == NULL) {
        printf("Failed to read input.\n");
        return 1;
    }

    input[strcspn(input, "\n")] = '\0';

    char *word = strtok(input, " \t");
    while (word != NULL) {
        int isDuplicate = 0;
        for (int i = 0; i < uniqueCount; i++) {
            if (strcmp(unique[i], word) == 0) {
                isDuplicate = 1;
                break;
            }
        }

        if (!isDuplicate && uniqueCount < MAX_WORDS) {
            unique[uniqueCount] = word;
            uniqueCount++;
        }

        word = strtok(NULL, " \t");
    }

    printf("Unique words: ");
    for (int i = 0; i < uniqueCount; i++) {
        if (i > 0) {
            printf(" ");
        }
        printf("%s", unique[i]);
    }
    printf("\n");

    return 0;
}
# Output:
<img width="392" height="102" alt="Screenshot 2026-12-26 070153" src="https://github.com/user-attachments/assets/ce7c5ea8-5098-4c9d-8baa-6ddee83354dc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

