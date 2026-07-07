# Sudhanshu_calc
Calcultator
def calculator():
    try:
        num1 = float(input("Enter first number: "))
        operator = input("Enter operator (+, -, *, /): ")
        num2 = float(input("Enter second number: "))
        # Perform calculations and handle division by zero
    except ValueError:
        print("Invalid input.")
        
