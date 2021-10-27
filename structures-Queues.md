The [`Queue`](https://github.com/mentix02/NagData/blob/master/src/com/nagarro/NagData/queue/Queue.java#L33) interface provides some basic methods any self respectable queue should provide.

* `peek` - returns element in front of queue
* `enqueue` - adds element to queue
* `dequeue` - removes and returns element in front of queue
* `isEmpty` - self explanatory
* `makeReverseQueue` - returns a cloned queue in reversed order

NagData implements [`Queue`](https://github.com/mentix02/NagData/blob/master/src/com/nagarro/NagData/queue/Queue.java#L33) via these classes - 

### [LinearQueue](../blob/master/src/com/nagarro/NagData/queue/LinearQueue.java)

The simplest queue of all - it's simply a wrapper around [`LinkedList`](../blob/master/src/com/nagarro/NagData/LinkedList.java) and has all the same time complexities.

## Priority Queues

A [priority queue](https://en.wikipedia.org/wiki/Priority_queue) is an abstract data type that can be implemented in a multitude of ways - the most common implementations use a [heap](https://en.wikipedia.org/wiki/Heap_(data_structure)). Each element of a priority queue translate into a "priority" and the two different implementations provided in [`com.nagarro.NagData.queue`](../blob/master/src/com/nagarro/NagData/queue) manage their elements accordingly.

### [MaxPriorityQueue](../blob/master/src/com/nagarro/NagData/queue/MaxPriorityQueue.java)

Retrieves elements with maximum priority first.

### [MinPriorityQueue](../blob/master/src/com/nagarro/NagData/queue/MinPriorityQueue.java) 

Retrieves elements with minimum priority first.

### Priority Queue Time Complexities

| Operation        | Time Complexity |
|------------------|-----------------|
| peek             | O(1)            |
| contains(el)     | O(n)            |
| enqueue(el)      | O(log n)        |
| dequeue          | O(log n)        |
| makeReverseQueue | O(n * log n)    |
