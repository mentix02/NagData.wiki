The [`NTree<E>`](../blob/master/src/com/nagarro/NagData/NTree.java) provides the implementation of a generic tree with an unbounded number of nodes for its children. Each node simply holds some data of type `E` and holds a [`LinkedList<NTree<E>>`](../blob/master/src/com/nagarro/NagData/LinkedList.java) of its children.

Insertion of a child simply equates to pushing a new `NTree<E>` node at the back of the children list.

The iterator is implemeted to traverse breadth first but methods to print the tree as a string of nodes in depth first (pre & post) order are also provided.

### Example

```java
/*
 Builds the following tree -

          0
        / | \
       /  |  \
      1   2   3
     / \    / | \
    4   5  6  7  8
              |
              9

*/

NTree<Integer> tree = new NTree<>(0);
NTree<Integer> r1 = tree.addChild(1);
tree.addChild(2);
NTree<Integer> r3 = tree.addChild(3);
r1.addChild(4);
r1.addChild(5);
r3.addChild(6);
NTree<Integer> r31 = r3.addChild(7);
r3.addChild(8);
r31.addChild(9);

System.out.println(tree.strDepthFirstPreOrder()); // 0 1 4 5 2 3 6 7 9 8

System.out.println(tree.strDepthFirstPostOrder()); // 4 5 1 2 6 9 7 8 3 0

for (Integer el : tree)
    System.out.print(el + " ");
// 0 1 2 3 4 5 6 7 8 9 

System.out.println();

for (int level = 0; level < tree.depth(); level++) {
    System.out.println(tree.elementsAtLevel(level));
}
/*
[ 0 ]
[ 1, 2, 3 ]
[ 4, 5, 6, 7, 8 ]
[ 9 ]
*/

```

### Time Complexities

| Operation          | Time Complexity |
|--------------------|-----------------|
| size               | O(n)            |
| isLeaf             | O(1)            |
| elementsAtLevel(l) | O(l)            |
| depth              | O(n)            |
| contains(el)       | O(n)            |
| addChild(el)       | O(1)            |
| removeChild        | O(1)            |