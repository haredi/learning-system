# 01 — Types, values and references

**Mental model:** a variable holds one value — a primitive holds the number, an object variable holds a reference (an arrow). `=` and method calls copy that value, never the object.

```text
Point p ──► [ reference ] ──────► Point object
            └── copied ───┘        └── NOT copied
```

**Key rule:** Java is always pass-by-value. For objects, the value is the reference.

| In a method | Caller sees it? |
|---|---|
| `pt.x = 0` (change object through the arrow) | Yes |
| `pt = new Point(...)` (re-point the copy) | No |

**Classic trap:**
```java
Integer a = 500, b = 500;
a == b;                    // false — two objects; cache is only -128..127
int n = map.get("missing"); // NullPointerException — unboxing null
```

**Interview answer (30 s):** Java always passes by value. For an object the value passed is the reference, so the method can change the shared object but cannot make the caller's variable point elsewhere — which is why `swap(a, b)` cannot work. Java is not purely OO: primitives are not objects, and wrappers plus autoboxing bridge them.

**My mistake:** thought re-assigning a parameter changes the caller's object (re-tested OK) · said "copies the reference, not the value" → the reference IS the value; the object is what is not copied · needed the solution for the exercise · in the drill named no autoboxing danger → `==` above 127 and unboxing `null` · gave "not purely OO" with one reason → primitives AND static members.

**Source:** The Java Language Specification, ch. 4 "Types, Values, and Variables"; §5.1.7 "Boxing Conversion".
