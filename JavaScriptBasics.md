# JavaScript language basics

## Comment
 - Putting two slashes in front of a line makes it a comment.
 - A comment will not be executed at all, it's simply for notes

Example:
```
// this is a comment
```

## Statement
 - Each statement in javascript ends with a ; or a new line.
 - A statement is a piece of code that is executed
 - A statement block starts with a { and ends with a }
 - In a statement block, you may place multiple statements in a row to be executed one after another

Example:
```
4+7; // this is a statement
{      // this is the start of a statement block
  2+2; // and it encompasses this statement
  5-3; // and this statement
}      // the statement block is over and exited
```

## Named value
 - A statement starting with const is creating a named value
 - A named value can hold whatever you assign it to hold with the = symbol
 - A named value created with const cannot be assigned a second time with an = because it is a constant and may not change
 - A named value inside of a statement block may not be referenced outside of that statement block, rather named values in a statement block only exist in that statement block.

Example:
```
const thisNameValueHoldsTwelve = 5+7;
```

## Functions
 - A function allows you to create a statement block which you will execute more than once
 - A function is defined by the => operator.
 - The left side of the => operator has the list of parameters that go into the function
    - A parameter is a named value that is assigned when the function is called
    - A parameter is available inside of the functions statement block, but not outside of it
    - Multiple parameters can be separated by commas
 - The right side of the => will hold a statement block to execute
 - The statement block may return a value to the caller of the function with the return statement.
 - A function may be called by executing it with parameters in parentheses
    - When the function is assigned to a named value, you will execute it with that named value

Example:
```
const add = (a, b) => { return a+b; } // this defines and assigns the function with two parameters that are used in the statement block
const seven = add(2, 5); // this executes the function and assigns the result
const nine = add(4, 5); // a function may be executed many times with different values handed in to the parameters
```

## Arrays
 - An array is multiple values in order
 - An array is defined starting with a [ and ending with a ]
 - The items of an array are placed between the [ and ] and separated by commas
    - Example: `const threeNumbers = [33, 2, 85];`
 - The items of an array may be accessed by their index which is the number of item they are
    - To specify the index to access, place it inbetween `[]` after the name of the named value holding the array
    - **Array indexes always start at 0 and count up from there**
    - Example: `threeNumbers[0];` - this would result in the value `33` as its the first item in the array defined in previous example

## String
 - A string has text and is placed between a ' and a '

## Exercise!

Head to https://replit.com/languages/javascript and paste the following code block into the left hand side of the page and click run. You will see on the right side that it prints the results are not correct!

Use the information above this to change the statement block for the `getSumOfArray` function until it is returning a correct value!

```
const getSumOfArray = (anArrayToSum) => {
  return 0; // This is not what this function should return
}

const arrayOfThreeOnes = [1, 1, 1];
const sumOfThreeOnesArray = getSumOfArray(arrayOfThreeOnes);
const whatTheSumShouldBe = 3;

console.log('sumOfThreeOnesArray', sumOfThreeOnesArray);

// The == operator compares two values to see if they are the same, returning true or false depending on if they are the same
console.log('sumOfThreeOnesArray == whatTheSumShouldBe', sumOfThreeOnesArray == whatTheSumShouldBe);
```