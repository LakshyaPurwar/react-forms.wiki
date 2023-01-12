1. # Taking input in the form

## There are 2 ways for this : 

### 2.First is using state variable to store the input and listening to every keystroke to update the state variable
### 3.Using useRef to attach a ref to the input field , then reading it when required using [inputRef.current.value]

Advantages and Disadvantages : 
1. ref should be used when we want to use the value of the input field once and do not want to reset the input field.

2. Reason : Manipulating inputRef directly manipulates the dom ,which is against the core functionality of React.
   Manipulating the dom should be left to react.

3.Advantages of using state variable:

* A. Since , updation is done at every key stroke , we can provide user feedback at every keystroke.
*  B. By simply setting the value of the input field to the state variable , proper 2 way binding can be carried out.
* C. The value can be used throughout the program.

