## arrays

## array lists

An **array list** is an array that can grow and shrink.

### Usage Code
```java
public static void main(String[] arguments) {
   MyArrayList arrayList = new MyArrayList();
   arrayList.add(5.0f);
}
```

### Implementation
```c
struct MyArrayList {
    double array[];
    int length;

    void add(double element) {
        ...
    }
}
```

# linked lists