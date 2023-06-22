class Car:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

    def start_engine(self):
        print("Engine started.")

    def stop_engine(self):
        print("Engine stopped.")

# Create an instance of the Car class
my_car = Car("Toyota", "Camry", 2022)

# Access the attributes of the instance
print(my_car.make)  # Output: Toyota
print(my_car.model)  # Output: Camry

---

Certainly! Let's break down the code and explain each part:

```python
class Car:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

    def start_engine(self):
        print("Engine started.")

    def stop_engine(self):
        print("Engine stopped.")
```

- The code begins with the declaration of a class named `Car`. Classes serve as blueprints for creating objects.
- Inside the `Car` class, we define several methods. The `__init__` method is a special method called the constructor. It is automatically called when a new object is created from the class. The `self` parameter refers to the instance of the object being created. The `make`, `model`, and `year` parameters are used to initialize the attributes of the instance.
- The `start_engine` and `stop_engine` methods are regular methods of the `Car` class. They define behaviors that the objects created from the class can perform.

```python
my_car = Car("Toyota", "Camry", 2022)
```

- This line creates an instance of the `Car` class called `my_car`. The arguments `"Toyota"`, `"Camry"`, and `2022` are passed to the `__init__` method to initialize the attributes of the instance.

```python
print(my_car.make)  # Output: Toyota
print(my_car.model)  # Output: Camry
print(my_car.year)  # Output: 2022
```

- These lines access and print the values of the attributes `make`, `model`, and `year` of the `my_car` instance. The dot notation (`my_car.make`) is used to access the attributes of the instance.

```python
my_car.start_engine()  # Output: Engine started.
my_car.stop_engine()  # Output: Engine stopped.
```

- These lines call the `start_engine` and `stop_engine` methods of the `my_car` instance, which perform the actions of starting and stopping the car's engine. The methods are called using dot notation (`my_car.start_engine()`).

Overall, the code demonstrates the concept of creating a class `Car`, defining its attributes and methods, and creating an instance of the class with specific attribute values. The instance can then access its attributes and perform its defined behaviors.

---

Explanation

Certainly! Let's break down the code and explain each part:

```python
class Car:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year

    def start_engine(self):
        print("Engine started.")

    def stop_engine(self):
        print("Engine stopped.")
```

- The code begins with the declaration of a class named `Car`. Classes serve as blueprints for creating objects.
- Inside the `Car` class, we define several methods. The `__init__` method is a special method called the constructor. It is automatically called when a new object is created from the class. The `self` parameter refers to the instance of the object being created. The `make`, `model`, and `year` parameters are used to initialize the attributes of the instance.
- The `start_engine` and `stop_engine` methods are regular methods of the `Car` class. They define behaviors that the objects created from the class can perform.

```python
my_car = Car("Toyota", "Camry", 2022)
```

- This line creates an instance of the `Car` class called `my_car`. The arguments `"Toyota"`, `"Camry"`, and `2022` are passed to the `__init__` method to initialize the attributes of the instance.

```python
print(my_car.make)  # Output: Toyota
print(my_car.model)  # Output: Camry
print(my_car.year)  # Output: 2022
```

- These lines access and print the values of the attributes `make`, `model`, and `year` of the `my_car` instance. The dot notation (`my_car.make`) is used to access the attributes of the instance.

```python
my_car.start_engine()  # Output: Engine started.
my_car.stop_engine()  # Output: Engine stopped.
```

- These lines call the `start_engine` and `stop_engine` methods of the `my_car` instance, which perform the actions of starting and stopping the car's engine. The methods are called using dot notation (`my_car.start_engine()`).

Overall, the code demonstrates the concept of creating a class `Car`, defining its attributes and methods, and creating an instance of the class with specific attribute values. The instance can then access its attributes and perform its defined behaviors.





print(my_car.year)  # Output: 2022

# Call the methods of the instance
my_car.start_engine()  # Output: Engine started.
my_car.stop_engine()  # Output: Engine stopped.
