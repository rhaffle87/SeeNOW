# Chapter 02: Python Programming Basics

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 4

---

## Isi Materi & Narasi Pembelajaran

### Modul: 2.1 Introduction to Python

#### 1. Installing Python on Linux
Compile from source and create a symbolic link:

```bash
./configure
make && make install
mv /usr/bin/python /usr/bin/python.bak
ln -s /usr/local/bin/python3 /usr/bin/python
```

#### 2. Installing Python on Windows
1. Download the official Python setup program (`python-3.x.exe`) from `python.org`.
2. Double-click the installer to run setup.
3. Add Python to Environment Variables: open **My Computer > Properties > Advanced > Environment Variables**, and append the Python installation path to `Path`.
4. Verify the installation via command prompt:

```bash
C:\Users\user> python
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello World")
Hello World
```

On Linux:

```bash
root@linux:~# python3
Type "help", "copyright", "credits" or "license" for more information.
```

#### 3. Executing a Python Program
Three common ways to run Python code:
- Enter Python commands directly in the Linux terminal interactive shell.
- Enter Python commands in the Windows Command Prompt (DOS prompt).
- Save Python statements into a `.py` script file and execute it from the command line:

```bash
python hello.py
# Output: hello world !
```

#### 4. Quick Quiz
1. Python is a dynamic interpretive language. **(A. True / B. False)** — *Answer: A. True*

---

### Modul: 2.2.1 Python Programming Basics-1

#### Course Contents
1. Lists and Tuples
2. Dictionaries
3. Strings
4. Conditional and Looping Statements
5. Functions
6. Object-Oriented Programming
7. Date and Time
8. Regular Expressions
9. File Manipulation

#### 1. Lists
- A **list** is expressed using square brackets `[]`.
- A list is an ordered, mutable collection of elements that you can add to or delete from at any time.
- Elements in a list can have different data types and are accessed by index: forward indexing starts at `0`, and reverse indexing starts at `-1`.

**Common Operations & Methods on Lists:**
- **Operations:** Access by index, slice/interception (`list[start:end]`), concatenate/repeat (`+`, `*`), add (`append`, `insert`), delete (`del`).
- **Methods:** `list.append(obj)`, `list.count(obj)`, `list.extend(seq)`, `list.insert(index, obj)`, `list.pop(obj=list[-1])`, `list.remove(obj)`, `list.sort([func])`.

#### 2. Tuples
- A **tuple** is expressed using parentheses `()`.
- Creating a tuple simply requires placing elements inside parentheses separated by commas.
- Unlike a list, a tuple is **immutable** (cannot be modified once initialized) and does not support `append()`, though it supports the same indexing and slicing methods as a list.
- Because tuples are unchangeable, code using tuples is safer; prefer tuples over lists whenever data should remain constant.

---

### Modul: 2.2.2 Python Programming Basics-2

#### 1. Getting the Current Date and Time
```python
from datetime import datetime
now = datetime.now()
print(now)
print(type(now))  # <class 'datetime.datetime'>
```

#### 2. Converting `datetime` to Timestamp
Epoch time is defined as **January 1, 1970, 00:00:00 UTC+00:00** (recorded as `0`; timestamps before 1970 are negative). The current timestamp is the number of seconds elapsed since epoch time:

```python
from datetime import datetime
dt = datetime(2015, 4, 19, 12, 20)  # Create specified datetime
dt.timestamp()                      # Convert datetime into timestamp
```

#### 3. Converting Timestamp to `datetime`
```python
from datetime import datetime
print(datetime.fromtimestamp(t))     # Local time
print(datetime.utcfromtimestamp(t))  # UTC time
```

#### 4. Converting Local Time to UTC Time
```python
from datetime import datetime, timedelta, timezone
tz_utc_8 = timezone(timedelta(hours=8))  # Create UTC+8:00 timezone
dt = now.replace(tzinfo=tz_utc_8)        # Force timezone to UTC+8:00
```

---

### Modul: 2.2.3 Python Programming Basics-3

#### 1. File Manipulation
```python
# Reading lines from a file
for line in lines:
    print(line)
f.close()
```

**Common File Object Methods:**
- `f.write("a")`: Write string data to the file.
- `f.readline()`: Read a single line from the file.
- `f.read(size)`: Read up to `size` bytes/characters from the file.

#### 2. Batch Renaming Files with `os`
```python
import os

dirName = input("enter specified folder: ")
fileNames = os.listdir(dirName)
os.chdir(dirName)
for name in fileNames:
    os.rename(name, "zhangsan" + name)
```

#### 3. Quick Quiz & Summary
1. Python is an object-oriented programming language. Which of the following are Python objects?
   - **A. Function, B. Module, C. String, D. Number** *(All of them are objects in Python)*
2. Which of the following is **not** a Python file object manipulation method?
   - A. `open` / **B. `delete`** / C. `write` / D. `read` *(Answer: B. `delete`)*

**Summary & References:**
- This module covers Python environment setup, basic syntax, expressions, variables, data structures, control statements, strings, functions, modules, and file I/O.
- Official Site: `https://www.python.org`
- Recommended Books: *Learning Python*, *Python Standard Library*, *Programming Python*.
