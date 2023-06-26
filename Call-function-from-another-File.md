To call a Python function with parameters from both a file and the command prompt, you can combine the approaches mentioned earlier. Here's an example:

File: `example.py`

```python
import sys

def greet(name):
    print(f"Hello, {name}!")

# Retrieve the command-line argument
name = sys.argv[1]

# Call the greet function with the command-line argument
greet(name)

# Call the greet function from another file with a parameter
import file2
file2.greet("Alice")
```

File: `file2.py`

```python
def greet(name):
    print(f"Greetings from file2, {name}!")
```

In this example, we have the main file `example.py` and another file `file2.py`.

In `example.py`, we import the `sys` module to access the command-line arguments. We define a function called `greet` that takes a `name` parameter and prints a greeting message.

First, we retrieve the command-line argument using `sys.argv[1]` and call the `greet` function with that argument.

Next, we import `file2` and call the `greet` function from `file2.py` with the argument "Alice".

When you run `example.py` from the command prompt and provide a command-line argument, it will be used as the parameter for the `greet` function. Additionally, the `greet` function in `file2.py` will also be called with the parameter "Alice".

For example, running the following command:
```
python example.py Bob
```

will output:
```
Hello, Bob!
Greetings from file2, Alice!
```

By combining the use of command-line arguments and importing functions from other files, you can call Python functions with parameters from both the command prompt and other Python files.