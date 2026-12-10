# Python Assignment 1: Data Structures – Strings & Tuples

This repository contains Python solutions for **Assignment 1: Data Structures – Strings & Tuples**, implemented using Python 3.

The assignment covers basic string operations, string methods, tuple operations, indexing, slicing, concatenation, and repetition.

## 📂 Files

- `assignment_1_strings_tuples.ipynb` – Jupyter Notebook containing Markdown explanations and Python code for all questions.

## 📚 Topics Covered

### 1. String Concatenation

- Reads the user's name using `input()`.
- Combines two strings using the `+` operator.
- Displays a personalized welcome message.

**Code:**
```python
string1 = "Hello "
string2 = input("Enter your Name: ")

greeting = string1 + string2
print(greeting)

string3 = ", welcome to Python programming"
full_string = greeting + string3
print(full_string)
```

### 2. String Slicing and Indexing

Uses string indexing and slicing to extract specific characters and portions of a string.

Operations performed:

- First character using `[0]`.
- Last character using `[-1]`.
- First 5 characters using `[:5]`.
- Last 11 characters using `[-11:]`.
- Reverse a string using `[::-1]`.
- Extract the word "Python" using `[23:29]`.

**Code:**
```python
print("a.", full_string[0])
print("b.", full_string[-1])
print("c.", full_string[:5])
print("d.", full_string[-11:])
print("e.", full_string[::-1])
print("f.", full_string[23:29])
```

### 3. String Methods

Demonstrates commonly used Python string methods.

Methods used:

- `upper()` – Converts the string to uppercase.
- `lower()` – Converts the string to lowercase.
- `capitalize()` – Capitalizes the first character.
- `count()` – Counts occurrences of a character.
- `replace()` – Replaces a specified word with another word.

**Code:**
```python
strM = "Python beginner tutorial"

upper_str = strM.upper()
print("a.", upper_str)

lower_str = strM.lower()
print("b.", lower_str)

cap_str = lower_str.capitalize()
print("c.", cap_str)

t_count = strM.count('t')
print("d.", t_count)

replaced_str = strM.replace("Python", "Machine Learning")
print("e.", replaced_str)
```

### 4. Tuple Operations

Demonstrates tuple creation, concatenation, repetition, and accessing elements.

Operations performed:

- Creates two tuples.
- Combines tuples using the `+` operator.
- Repeats tuple elements three times using `*`.
- Accesses the third element using indexing.
- Extracts the first three elements using slicing.
- Extracts the last three elements using slicing.

**Code:**
```python
t1 = (10, 20, 30)
t2 = (40, 50, 60)

t_combine = t1 + t2
print("a.", t_combine)

t_repeat = t_combine * 3
print("b.", t_repeat)

print("c.", t_combine[2])
print("d.", t_combine[:3])
print("e.", t_combine[-3:])
```

## 🛠️ Requirements

- Python 3
- Jupyter Notebook or JupyterLab

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone <your-repository-link>
   ```

2. Open the project folder:

   ```bash
   cd Python-Assignment-1
   ```

3. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `assignment_1_strings_tuples.ipynb`.

5. Run all cells from top to bottom.

**Note:** Question 2 uses the `full_string` variable created in Question 1, so execute the cells in order.

## 🎯 Learning Outcomes

After completing this assignment, you will understand:

- String concatenation and manipulation.
- String indexing and slicing.
- Built-in Python string methods.
- Tuple creation and concatenation.
- Tuple repetition and element access.
- Basic Python data structure operations.

---

**Assignment:** Python Assignment 1  
**Topic:** Data Structures – Strings & Tuples  
**Language:** Python 3
