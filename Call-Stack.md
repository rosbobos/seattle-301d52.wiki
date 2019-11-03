## What is a call stack?
A call stack is a mechanism for an interpreter. 
* When the script calls a function the interpreter add it to the call stack. It then starts carrying out that function
* functions that are called by the previous function will be added to the stack further up (cause it stacks up like a laundry pile) when it is reached it will be called.
* when a function is finished then the interpreter will take it off of the stack and continue where it left off
* If the stack takes up more space than it is assigned to then it results in a stack-overflow error. Much like too much laundry can trip you up and cause problems