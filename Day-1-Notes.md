# Day 1

* "Grab upstream" means run 'git pull upstream master'
* DO NOT merge into master. Only make pull requests so they can comment. 
* New branch for lab b. 

Arrow functions do not bind "this", so the context of "this" bubbles up to the global window object, which is the next-nearest enclosing scope. Therefore, you will want to avoid using an arrow function in a constructor or any method that needs to use "this" to behave properly.

Still use parentheses even for one parameter to indicate your eyes that it's a function.
