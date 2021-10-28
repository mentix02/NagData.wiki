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

### Example

```java
Vector<Integer> v = new Vector<>();

System.out.println(v.size());     // 0
System.out.println(v.capacity()); // 1 << 4 => 16

for (int i = 0; i < Vector.MIN_INITIAL_CAPACITY; i++)
    v.add(i);

System.out.println(v.size());     // 16
System.out.println(v.capacity()); // 16

// Add 17th element
v.add(Vector.MIN_INITIAL_CAPACITY + 1);

System.out.println(v.size());     // 17
System.out.println(v.capacity()); // 32

for (int num : v) {
    System.out.printf("%d * %d = %d\n", num, num, num * num);
}

// Same loop as above, manually
for (int i = 0; i < v.size(); i++) {
    int num = v.get(i);
    System.out.printf("%d * %d = %d\n", num, num, num * num);
}
```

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
