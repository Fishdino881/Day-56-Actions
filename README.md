# Day-56-Actions

###  Overview

In PySpark, **actions** trigger the actual execution of transformations and return results to the driver or write data to storage.

Unlike transformations, actions are **eager**.

---

##  Common PySpark Actions

###  show()

```python
df.show()
```

###  collect()

```python
data = df.collect()
```

###  count()

```python
df.count()
```

###  take()

```python
df.take(5)
```

###  first()

```python
df.first()
```

###  write()

```python
df.write.csv("output/")
```

---

##  Key Points

* Actions **trigger execution**
* Results are returned or saved
* Use `collect()` carefully (can cause memory issues)

