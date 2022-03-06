# JavaScript language basics 2

**Remember any example listed you may copy and paste at https://replit.com/languages/javascript to execute and see behaviour, as well as modify and try different behaviours.**

## Types

 - String types hold text and exist between two quotes
    - Operations you can use strings in are just `+` to make two strings one string, or `===` to compare if they are equal
    - The quotes may be single quotes, double quotes, or tick marks (the key to the left of the 1 key)
    - Example: `'this is a string'` `"this is also a string"` `` `this too is a string` `` 
    - Example: `'this makes' + ' one string from ' + 'three strings'`
    - When a string needs a quote inside of it but not causing the string to be ended, you must "escape" the string with a \ or use different quotes.
      - Example: `'this string has a \' in it'`
      - Example: `"this string has a ' in it without escaping it"`
    - When a string needs a \ inside of it but not causing the letter afterwards to be escaped, it needs to be escaped with a \
      - Example: `'this string has a single \\ in it'` `'this string causes an error because this \ is trying to escape a space'`

 - Numbers hold numerical values such at 14328, including values with decimals such as 1.23132
    - Operations you can use with numbers are typical numerical operations such as `/` `+` `-` `*`, also comparison operators such as `>` and `<` and `===` for greater than, less than, and equality
      - Also `>=` and `<=` for greater than *or* equal to, and less than *or* equal to `1 > 1` is not true, but `1 >= 1` is
    - Numbers may only hold values up to certain minimums and maximums, this is  from -9007199254740991 to 9007199254740991
    - Numerical values with decimals are not always correct, due to how computers store and process their values.
      - Example: `0.2 * 0.1` should return `0.02`, however it returns `0.020000000000000004`
    - Numerical processing of values which cannot be calculated may result in a value called `NaN` which means "Not A Number"
      - Example: `1 / '1.1.1'` is attempting to divide a number by a string which cannot be a number, it results in `NaN`

 - Boolean values hold true or false, and nothing else
    - Boolean values are used to decide what to do in a condition
    - Operations for boolean values are:
      - `===` to compare two values and return whether they are equal
        - Example: `true === false` returns `false`, but `true === true` returns `true`
      - `!==` to compare two values and return whether they are **not** equal
        - Example: `true !== false` returns `true`, but `true !== true` returns `false`
      - `&&` to "and" two values and return whether they are both true
        - Example: `true && false` returns `false`, but `true && true` returns `true`
      - `||` to "or" two values and return whether either of them are true
        - Example: `true || false` returns `true`, but `false || false` returns `false`

**It is not advised to combine different types in a single operation, the resulting behaviour will be strange and unexpected.**
Example: `1 + '1'` is a bad idea, as is `1 + true` or `'true' === true`

## Conditional statements

### If

 - A conditional statement, also called an `if`, is in the form of `if (condition) { statement block }`
    - Example: `if (3 === 3) { console.log('Three does equal three'); }`
 - The `{ statement block }` section may contain a statement block, or a single statement without the `{}`s
    - Example `if (3 > 2) console.log('Three is greater than two');`

### Else

 - A conditional statement may have an `else` which is executed when the condition is false
    - The else is after the end of the `if`s statement or statement block
    - Example: `if (3 > 5) console.log('well that isn\'t true'); else console.log('three is not greater than five!');`
    - Example:
      ```
      if (3 > 5) {
        console.log('well that isn\'t true');
      }
      else {
        console.log('three is not greater than five!');
      }
      ```

## Exercise!

You see `console.log('things', 'and stuff');` throughout, this is a function built into JavaScript that simply prints the values of the parameters you give it. Feel free to use it to find out what the value of a named value is.

```
// This function may use if conditions to decide what parameter name it should return, either 'numberOne', 'numberTwo', or 'numberThree'
const getLargestNumber = (numberOne, numberTwo, numberThree) => {
  return 'numberFour'; // This is not what this function should return, there's no parameter named that!
}

const four = 4;
const six = 6;
const two = -2;
const expectedResult = 'numberTwo';
const largestNumberFunctionReturns = getLargestNumber(four, six, two);

console.log('largestNumberFunctionReturns: "' + largestNumberFunctionReturns + '"');
console.log('expectedResult: "' + expectedResult + '"');
console.log('largestNumberFunctionReturns == expectedResult', largestNumberFunctionReturns == expectedResult);
```