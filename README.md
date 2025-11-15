# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response
## Definitions



According to https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex   

and

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf

The ``findIndex()`` method of Array instances returns the index of the first element in an array that satisfies the provided testing function. If no elements satisfy the testing function, -1 is returned.


The ``indexOf()`` method of ``Array`` instances returns the first index at which a given element can be found in the array, or -1 if it is not present

# Differences

``indexOf()``

- ``indexOf()`` is used to find the index of the **first occurence of a specific value**.

- The parameters takes the value to search for as its argument.

- Uses strict equality ``===`` for comparison. It works perfect for primitive values (numbers, strings, booleans).


``findIndex()``

- ``findIndex()`` is used to find the index of the first element in an array **that satisfies a specific condition**.

- The parametes take a callback function. The function is executed for each element in the array. It takes the current element, its index, and the array itself as arguments. Returns a truthy value to show a matching element has been found and a falsy value otherwise.


Examples:

**indexOf()**:
```js 
const numbers = [5, 10, 15, 20, 25]
const index = numbers.indexOf(25) // index will be 4 
const noNumber = numbers.indexOf(30) // should return -1
```

**findIndex()**:
```js
const players = [{jerseyNumber: 14, playerName = 'Majeed'} {jerseyNumber: 35, playerName: 'Kevin Durant'}]
constjeedIndex = players.findIndex(player => player.name === 'Majeed') // Jeeds index will be 0
const playerPoints = player.findIndex(player.points > 40) // Should return -1 if not found
```
## When to use:

- For **indexOf()**, you would use this method when you're searching for a specific value in an array or string.

- For **findIndex()**, you would use this method when youre searching for an element in an array that satisfies a specific condition.