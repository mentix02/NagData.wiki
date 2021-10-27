The [LinkedList](../blob/master/src/com/nagarro/NagData/LinkedList.java) class implements a generic [doubly linked list](https://en.wikipedia.org/wiki/Doubly_linked_list). 

### Example

```java
LinkedList<Integer> list = new LinkedList<>();

list.add(0);
list.add(1);

int f0Temp, f0 = 0, f1 = 1;

while (f0 < 10) {
    f0Temp = f0;
    f0 = f1;
    f1 = f0Temp + f1;
    list.add(f1);
}

System.out.println(list);
// [ 0, 1, 1, 2, 3, 5, 8, 13, 21 ]

for (int num : list)
    System.out.print(num);
// 01123581321
```

### Time Complexities

| Operation    | Average Case | Amortized Worst Case |
|--------------|--------------|----------------------|
| getFirst     | O(1)         | O(1)                 |
| getLast      | O(1)         | O(1)                 |
| get(n)       | O(n)         | O(n)                 |
| contains(el) | O(n)         | O(n)                 |
| addLast(el)  | O(1)         | O(1)                 |
| addFirst(el) | O(1)         | O(1)                 |
| add(k, el)   | O(k)         | O(k)                 |
| removeFirst  | O(1)         | O(1)                 |
| removeLast   | O(1)         | O(1)                 |
| remove(k)    | O(k)         | O(k)                 |
| selfReverse  | O(n)         | O(n)                 |
| getCenter    | O(n)         | O(n)                 |
| size         | O(1)         | O(1)                 |