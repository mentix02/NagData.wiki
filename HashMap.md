[HashMap](../blob/master/src/com/nagarro/NagData/map/HashMap.java) implements [hash table](https://en.wikipedia.org/wiki/Hash_table) using a bucket array of linked lists. It is used to store data in key-value pairs with fast access and insertion.

### Example

```java
import com.nagarro.NagData.Vector;
import com.nagarro.NagData.map.HashMap;
import com.nagarro.NagData.map.MapEntry;

import java.util.concurrent.ThreadLocalRandom;

public class Main {

    static Vector<Integer> randomScore() {
        Vector<Integer> scores = new Vector<>(5);
        for (int score = 0; score < 5; score++)
            scores.add(ThreadLocalRandom.current().nextInt(0, 101));
        return scores;
    }

    public static void main(String[] args) {
        String[] names = {"Manan", "Joe", "Aryan", "John"};
        HashMap<String, Vector<Integer>> grades = new HashMap<>();

        for (String name : names) {
            grades.put(name, randomScore());
        }

        grades.remove("Joe");

        for (MapEntry<String, Vector<Integer>> grade : grades) {
            int total = 0;
            for (int score : grade.getValue())
                total += score;
            System.out.printf("%s:\t%d/500\n", grade.getKey(), total);
        }

    }
}
```

### Time Complexities

| Operation     | Average Time Complexity | Worst Case Complexity |
|---------------|-------------------------|-----------------------|
| size          | O(1)                    | O(1)                  |
| bucketsLength | O(1)                    | O(1)                  |
| get(k)        | O(1)                    | O(n)                  |
| put(k,v)      | O(1)                    | O(n)                  |
| contains(k)   | O(1)                    | O(n)                  |
| remove(k)     | O(1)                    | O(n)                  |
