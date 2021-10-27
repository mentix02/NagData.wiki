## Welcome to the NagData wiki!

NagData is an effort at implementing some commonly used data structures entirely from scratch in Java. 

Why? 

Because it's fun (and my internship required me to do it anyway).

The data structures use almost 0 code from the standard `java.util` package and mostly build on top of each other, extending and inheriting their way around.

All of them implement the [`NagCollection`](https://github.com/mentix02/NagData/blob/master/src/com/nagarro/NagData/NagCollection.java#L3) interface and are thus iterable via the range based `for` loop. Their APIs have been heavily modeled after their corresponding (or similar) `java.util` collection and that is very much intentional - yet that does not mean they're to be used as a drop-in replacement for the `java.util.Collection` interface.

The project uses JDK 1.8 and was developed using Amazon's [Corretto](https://aws.amazon.com/corretto/) distribution. 

## Index

1. [LinkedList](wiki/LinkedList)
2. [HashMap](wiki/HashMap)
3. [Queues](wiki/Queues)
4. [NTree](wiki/NTree)
5. [Stack](wiki/Stack)
6. [Vector](wiki/Vector)

