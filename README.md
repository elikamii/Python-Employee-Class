# Python-Employee-Class
class Employee:
  class Employee:
    # Class Variable: Shared among all instances
    RAISE_PERCENT = 0.05

    # Constructor method
    def __init__(self, name, title):
        self.name = name
        self.title = title

    # Method to display employee information
    def display_info(self):
        print(f"Name: {self.name}, Title: {self.title}")

    # Method to apply a promotion/raise (changing the title)
    def apply_promotion(self, new_title):
        self.title = new_title
        print(f"[Promotion Applied] New Title for {self.name}: {self.title}")

# Create an instance (object)
employee2 = Employee("Bob Johnson", "Junior Developer")

# Display initial info
print("--- Initial Status ---")
employee2.display_info()

# Apply a promotion (edit)
print("\n--- Applying Promotion ---")
employee2.apply_promotion("Senior Developer")

# Display updated info
print("\n--- Updated Status ---")
employee2.display_info()
print(f"Default Raise Percentage: {Employee.RAISE_PERCENT * 100}%") # Accessing class variable
