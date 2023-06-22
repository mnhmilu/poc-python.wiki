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
print(my_car.year)  # Output: 2022

# Call the methods of the instance
my_car.start_engine()  # Output: Engine started.
my_car.stop_engine()  # Output: Engine stopped.
