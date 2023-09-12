Welcome to the JavaPractice wiki!

## 2023-09-12

- Working with Java collections, using priority queue methods offer and poll. It implements comparator interface? So constructor requires a comparator, and I pass in lambda expressions. Again, working with collections means it should contain objects as elements, not primitives. 
- Referring to GPT, I can take advantage of priority queue's natural ordering (default is prioritize minimum values) and the built-in Comparator, which can create one that reverses the natural order. I don't need to create my own class and methods, just use the built in add & poll. `add` throws an `IllegalStateException` if the queue is bounded and full, whereas offer just returns `false`. Queues are not bounded by default, you need to specify a first integer argument for the constructor to do so.