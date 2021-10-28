Simply a wrapper around the [Vector](../wiki/Vector) class with convenience methods - 

* `peek` returns the element at the end of the stack
* `push` adds an element to the beginning of the stack
* `pop` returns and removes the element at the end of the stack

### Example

```java
import com.nagarro.NagData.Stack;

import java.util.EmptyStackException;

Stack<Integer> stack = new Stack<>();

for (int i = 0; i < 10; i++)
    stack.push(i);

for (int i = 0; i < 20; i++)
    System.out.println(stack.pop());
// 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0 

System.out.println();
try {
    stack.pop(); // throws EmptyStackException
} catch (EmptyStackException e) {
    System.out.println("nothing to pop!");
}
// "nothing to pop!"
```