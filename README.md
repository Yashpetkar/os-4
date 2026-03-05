## Thread in Operating System (OS)

A **thread** is the **smallest unit of execution** inside a process.
A process can have **multiple threads** that run **concurrently** and share the same memory.

Think like this:

* **Process** → A program running (example: Chrome, VS Code)
* **Thread** → A task inside that program

Example:
In a browser:

* One thread loads the page
* One thread plays video
* One thread downloads files

So multiple tasks run at the same time.

### Characteristics of Threads

* Threads **share the same memory space**
* Threads are **lightweight** compared to processes
* Creation and switching of threads is **faster than processes**
* Threads improve **CPU utilization and performance**

### Components of a Thread

Each thread has its own:

* Thread ID
* Program Counter
* Register set
* Stack

But threads **share**:

* Code section
* Data section
* Files and resources

---

# Single Thread Example (Python)

A **single-threaded program** executes **one task at a time**.

### Code

```python
import time

def task():
    for i in range(5):
        print("Task running:", i)
        time.sleep(1)

start = time.time()   # start time

task()

end = time.time()     # end time

print("Execution Time:", end - start, "seconds")
```

### Output

```
Task running: 0
Task running: 1
Task running: 2
Task running: 3
Task running: 4
```

### Explanation

1. `import time` → used to pause execution
2. `def task()` → function that performs a task
3. `for i in range(5)` → loop runs 5 times
4. `print()` → prints message
5. `time.sleep(1)` → waits 1 second
6. Only **one task runs sequentially**

So execution order is:

```
Start → Task → Finish
```

---

# Multithreading in Python

**Multithreading** means **multiple threads execute tasks simultaneously**.

Python uses the **threading module**.

### Code

```python
import threading
import time

def task1():
    for i in range(5):
        print("Task 1:", i)
        time.sleep(1)

def task2():
    for i in range(5):
        print("Task 2:", i)
        time.sleep(1)

start = time.time()

t1 = threading.Thread(target=task1)
t2 = threading.Thread(target=task2)

t1.start()
t2.start()

t1.join()
t2.join()

end = time.time()

print("Execution Time:", end - start, "seconds")
```

---

### Explanation

#### 1. Import Libraries

```python
import threading
import time
```

* `threading` → used to create threads
* `time` → used for delay

---

#### 2. Create Functions

```
task1()
task2()
```

These functions represent **two separate tasks**.

---

#### 3. Create Threads

```
t1 = threading.Thread(target=task1)
t2 = threading.Thread(target=task2)
```

* `Thread()` creates a thread
* `target` specifies the function to run

---

#### 4. Start Threads

```
t1.start()
t2.start()
```

Now both tasks **run concurrently**.

---

#### 5. Wait for Threads to Finish

```
t1.join()
t2.join()
```

`join()` ensures the **main program waits until threads finish**.

---

### Example Output

```
Task 1: 0
Task 2: 0
Task 1: 1
Task 2: 1
Task 1: 2
Task 2: 2
Task 1: 3
Task 2: 3
Task 1: 4
Task 2: 4
Program finished
```

Here both tasks run **at the same time**.

---

# Difference: Single Thread vs Multithreading

| Feature   | Single Thread      | Multithreading                |
| --------- | ------------------ | ----------------------------- |
| Execution | One task at a time | Multiple tasks simultaneously |
| Speed     | Slower             | Faster                        |
| CPU Usage | Low                | Better utilization            |
| Example   | Simple programs    | Browsers, games, servers      |

---

# Real Life Examples of Multithreading

* **Web Browser**

  * Download thread
  * UI thread
  * Rendering thread

* **Game**

  * Graphics thread
  * Physics thread
  * Sound thread

* **Server**

  * One thread per user request

---
