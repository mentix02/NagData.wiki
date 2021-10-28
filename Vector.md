The Vector class provides an unbounded array. By defeault, arrays in Java cannot grow beyond the size that was allocated for them at runtime. But most data structures don't know the size of their inputs before hand.

### Growing Arrays

`Vector<E>` stores data internally in an `Object[] data` member and stores two variables to keep track of its capacity and size.

* `capacity` indicates the total size of the `data` array
* `length` is the number of elements currently stored in array

With each `add` call to the vector, the length variable in incremented. When we reac the point where `length == capacity`, we "grow" the `data` array - 

1. Create a new `Object[]` array twice as long as the old one ( `Object[] longerData = new Object[capacity * 2]` )
2. Copy old elements of Vector into this new longer array ( `System.arraycopy(oldData, 0, longerData, 0, capacity)` )
3. Replace `data` with `longerData` ( `data = longerData` )
4. Assign capacity its new value ( `capacity *= 2` )

Why grow the `Object` array to twice its old size on each growth instead of some fixed constant? To try to keep the append operation's time complexity `O(1)` on average with `O(n)` only on the rare worst case.

### Time Complexities

| Operation   | Average Time Complexity | Worst Case Complexity |
|-------------|-------------------------|-----------------------|
| add(el)     | O(1)                    | O(n)                  |
| add(i,el)   | O(n)                    | O(n)                  |
| size        | O(1)                    | O(1)                  |
| get(i)      | O(1)                    | O(1)                  |
| set(i,el)   | O(1)                    | O(1)                  |
| clear       | O(1)                    | O(1)                  |
| selfReverse | O(n)                    | O(n)                  |
| remove(i)   | O(n)                    | O(n)                  |
