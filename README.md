# homework-functions-etc

# === Global Variables ===
counter = 0
user_data = {}

# === Functions and Procedures ===

def add_numbers(a, b):
    result = a + b
    return result

def print_greeting(name="Guest"):
    message = f"Hello, {name}!"
    return message  # Task 1: Return instead of print

def increment_counter():
    global counter
    counter += 1
    print(f"Counter is now: {counter}")

def calculate_square():
    number = int(input("Enter a number to square: "))  # Task 2
    square = number * number
    print(f"Square of {number} is {square}")

def store_user_data():
    name = input("Enter your name: ")
    age = input("Enter your age: ")
    user_data[name] = age
    print("User data stored.")

def display_user_data():
    print("\n--- Stored User Data ---")
    for name, age in user_data.items():
        print(f"Name: {name}, Age: {age}")

# === Menu-Driven Program ===

def menu():
    while True:
        print("\n=== Main Menu ===")
        print("1. Add numbers")
        print("2. Greet user")
        print("3. Increment counter")
        print("4. Calculate square")
        print("5. Store user data")
        print("6. Display user data")
        print("0. Exit")

        choice = input("Choose an option: ")

        try:
            if choice == "1":
                a = int(input("Enter first number: "))
                b = int(input("Enter second number: "))
                print(f"Result: {add_numbers(a, b)}")
            elif choice == "2":
                name = input("Enter your name: ")
                print(print_greeting(name))
            elif choice == "3":
                increment_counter()
            elif choice == "4":
                calculate_square()
            elif choice == "5":
                store_user_data()
            elif choice == "6":
                display_user_data()
            elif choice == "0":
                print("Goodbye!")
                break
            else:
                print("Invalid choice. Please try again.")
        except Exception as e:
            print(f"Error: {e}")  # Task 4: Basic error handling

# === Run Program ===
menu()
