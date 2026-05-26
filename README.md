# Calculator
# Simple Calculator

print("=" * 40)
print("        SIMPLE CALCULATOR")
print("=" * 40)

while True:
    print("\n--- NEW CALCULATION ---")
    
    # Get numbers from user
    try:
        num1 = float(input("Enter first number: "))
        num2 = float(input("Enter second number: "))
    except ValueError:
        print("Please enter valid numbers!")
        continue
    
    # Show operation menu
    print("\nChoose operation:")
    print("1. Addition (+)")
    print("2. Subtraction (-)")
    print("3. Multiplication (*)")
    print("4. Division (/)")
    print("5. Exit")
    
    choice = input("\nEnter choice (1-5): ")
    
    # Perform calculation
    if choice == "1":
        result = num1 + num2
        print(f"\n{num1} + {num2} = {result}")
    elif choice == "2":
        result = num1 - num2
        print(f"\n{num1} - {num2} = {result}")
    elif choice == "3":
        result = num1 * num2
        print(f"\n{num1} × {num2} = {result}")
    elif choice == "4":
        if num2 == 0:
            print("\nError: Cannot divide by zero!")
        else:
            result = num1 / num2
            print(f"\n{num1} ÷ {num2} = {result}")
    elif choice == "5":
        print("\n" + "=" * 40)
        print("Thanks for using Calculator! Goodbye! ")
        print("=" * 40)
        break
    else:
        print("\nInvalid choice! Please choose 1-5.")
