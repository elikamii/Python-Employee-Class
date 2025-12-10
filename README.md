# Python-Employee-Class
class Employee:
    # Constructor method to initialize object attributes
    def __init__(self, name, title):
        self.name = name
        self.title = title

    # Method to display employee information
    def display_info(self):
        print(f"Employee Name: {self.name}")
        print(f"Title: {self.title}")

# Create an instance (object) of the Employee class
employee1 = Employee("Alice Smith", "Software Developer")

# Call the method on the object
employee1.display_info()
