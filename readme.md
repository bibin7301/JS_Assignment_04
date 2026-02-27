Assignment 04
Condition

### ###  1. Check if a number is positive or negative
Concept: if
Problem:
Write a program to check if a number is positive.
Example:
Input: 5 → Output: "Positive"
```

let input = 5
if (input < 0) {
    console.log("negative ");
}
else { console.log("positve"); }
```
### 2. Check if a number is even or odd
Concept: if-else
```
let Number = prompt("Enter a Number")

if (Number % 2 === 0) {
    alert(Number + " " + "is an even number")
}
else {
    alert(Number + " " + "is an odd number")
}
```
### 3. Check if a person is eligible to vote
Concept: if-else
Age ≥ 18 → “Eligible” otherwise “Not eligible”.
```
let Age = prompt("Enter your Age ")
if (Age >= 18) {
    alert("Eligible")
}
else { alert("Not eligible") }
```
### 4. Find the largest of two numbers
Concept: if-else
```
let a=10
let b=20
if(a>b){
    console.log("a is largest")
}   
else {
    console.log("b is largest");
}
```
### 5. Find the largest of three numbers
Concept: if-else if-else
```
let a = 10
let b = 20
let c = 30
if (a > b > c) {
    console.log("a is largest")
}
else if (b > c > a) {
    console.log("b is largest");
}
else {
    console.log("c is largest");
}
```
### 6. Check if a character is a vowel or consonant
Concept: if-else if-else
```
let character="a"
let ch = character.toLowerCase();

if (ch === "a" || ch === "e" || ch === "i" || ch === "o" || ch === "u") {
    console.log(character + " is a Vowel");
} else {
    console.log(character + " is a Consonant");
}
```
### 7. Grade the student based on marks
Concept: if-else if-else
Example:
90–100 → A
80–89 → B
70–79 → C
else → Fail
```
let Mark = prompt("Enter the mark")
if (Mark >= 90) {
    alert("A")
}
else if (Mark >= 80 && Mark <= 89) {
    alert("B")
}

else if (Mark >= 70 && Mark <= 79) {
    alert("C")
}
else {
    alert("Fail")
}

```
### 8. Check if a number is divisible by both 3 and 5
Concept: logical AND (&&)
```
let num = prompt("Enter a number:");

if (num % 3 === 0 && num % 5 === 0) {
  alert(num + " is divisible by both 3 and 5");
} else {
  alert(num + " is NOT divisible by both 3 and 5");
}
```
### 9. Check if a number is in a range (10 to 50)
Concept: logical AND (&&)
```
let number = prompt("Enter a number:");

if (number >= 10 && number <= 50)
  alert("Number is in range");
else
  alert("Number is out of range");
```

### 10. Check if a year is a leap year
Concept: combined conditions (&&, ||)
```
let year = 2024;

if ((year % 4 === 0 && year % 100 !== 0) || year % 400 === 0) {
    console.log("Leap Year");
} else {
    console.log("Not Leap Year");
}
```

### 11. Display day name based on day number
Concept: switch
1 → Monday
2 → Tuesday …
7 → Sunday
```
let day = 1;

switch (day) {
    case 1: console.log("Monday"); break;
    case 2: console.log("Tuesday"); break;
    case 3: console.log("Wednesday"); break;
    case 4: console.log("Thursday"); break;
    case 5: console.log("Friday"); break;
    case 6: console.log("Saturday"); break;
    case 7: console.log("Sunday"); break;
}
```
 ### 12. Basic Calculator (Add, Subtract, Multiply, Divide)
Concept: switch
Inputs: number1, number2, operator (+, -, *, /)
```
let number1 = 10;  
let number2 = 5;    
let operator = "+"; 

// Variable to store result
let result;

// Switch statement
switch (operator) {
  case "+":
    result = number1 + number2;
    break;

  case "-":
    result = number1 - number2;
    break;

  case "*":
    result = number1 * number2;
    break;

  case "/":
    if (number2 === 0) {
      result = "Cannot divide by zero!";
    } else {
      result = number1 / number2;
    }
    break;

  default:
    result = "Invalid operator!";
}


console.log("Number 1:", number1);
console.log("Number 2:", number2);
console.log("Operator:", operator);
console.log("Result:", result);
```
### 13. Check if a number is zero, positive, or negative
Concept: if-else if-else
```

let input = 5
if (input < 0) {
    console.log("negative ");
}
else if (input > 0) { console.log("positve"); }
else { console.log("zero");}

```
### 14. Check if a student passed or failed
Marks ≥ 40 → Pass
Else → Fail
```
let mark = 50
if (mark >= 40) { console.log("Pass"); }
else {
    console.log("Fail");
}
```
### 15. Check if a person is eligible for voting
```
let Name = prompt("Enter your Name")
let Age = prompt("Enter your Age ")
if (Age >= 18) {
    alert(Name + " " + "is eligible for votting")
}
else { alert(Name + " " + "is not eligible for votting") 
}
```

 ### 16. Check if the person has a fever (normal temperature: 98.6F)
 ```
 
let temperature = 100
if (temperature > 98.6) { console.log("Person has fever"); }
else {
    console.log("normal Temperature");
}
```

### 17. Check if someone has normal temperature: Normal temp= (98 to 98.9)
98.1 => normal
99 => not normal
97.9 => not normal
```
let temperature = 97
if (temperature >= 98 && temperature <= 98.9) {
    console.log("normal");
}
else { console.log("not normal"); }
```
### 18. You need to have 75% attendance to write the exam. Take the total number of classes and the number of attendances from the student and tell him if he can write the exam
```
let total = 100;
let attended = 70;

let percent = (attended / total) * 100;

if (percent >= 75)
  console.log("Eligible");
else
  console.log("Not Eligible");
  ```
 ### 19. 
 If(5>4){
Console.log(“First if”)
}
If(10 >= 6){
Console.log(“Second if”)
}
What will the output of the above code be?
```
First if
Second if
```
 ### 20.
  If(true){
Console.log(“1”)
}
If(false){
Console.log(“2”)
}
If(true){
Console.log(“3”)
   }
What will the output of the above code be?
```
1
3
```
### 21. What will be the output of the below code?
![21](image.png)

```
a scored half
b scored half
102
```
 ### 22. Write a chained if / else-if statement to fill in the following conditions
val  < 5  =>  Tiny
val  < 10  =>  Small
val  < 15  =>  Medium
val  < 20  => Large
val  >= 20  => Huge 
```

let val = 12; // change value to test

if (val < 5) {
  console.log("Tiny");
} else if (val < 10) {
  console.log("Small");
} else if (val < 15) {
  console.log("Medium");
} else if (val < 20) {
  console.log("Large");
} else {
  console.log("Huge");
}
```
### 23. Use the switch case and create an application with the following roles.
admin => gets full access
subAdmin => gets access to create and delete courses
testPrep => gets access to create and delete tests
user => gets access to consume contents

```
let role = "admin";

switch (role) {
    case "admin":
        console.log("Gets full access");
        break;

    case "subAdmin":
        console.log("Gets access to create and delete courses");
        break;

    case "testPrep":
        console.log("Gets access to create and delete tests");
        break;

    case "user":
        console.log("Gets access to consume contents");
        break;

    default:
        console.log("Invalid role");
}
```

### 24. Guess the output
let a = 5, b = 10;
if (a > b && b > 0) {
    console.log("X");
} else {
    console.log("Y");
}
```
Output = Y
```
### 25. Guess the output
let day = 3;
switch(day) {
    case 1: console.log("Mon"); break;
    case 2: console.log("Tue"); break;
    case 3: console.log("Wed"); break;
    default: console.log("Invalid");
}


```
Output = Wed
```





















