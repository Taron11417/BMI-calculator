"""
BMI Calculator
Author: Md Abul Hussain
Description:
    A simple Python program that calculates the Body Mass Index (BMI)
    based on user input for weight (kg) and height (m).
    It then classifies the BMI result according to WHO standards.
"""

def calculate_bmi(weight, height):
    """
    Calculate Body Mass Index (BMI)
    Formula: BMI = weight (kg) / (height (m))^2
    """
    return weight / (height ** 2)

def classify_bmi(bmi):
    """
    Classify BMI category according to WHO guidelines.
    """
    if bmi < 18.5:
        return "Underweight"
    elif 18.5 <= bmi < 24.9:
        return "Normal weight"
    elif 25 <= bmi < 29.9:
        return "Overweight"
    else:
        return "Obese"

def main():
    print("Welcome to the BMI Calculator!")
    try:
        # Take user input
        weight = float(input("Enter your weight in kilograms (kg): "))
        height = float(input("Enter your height in meters (m): "))

        # Calculate BMI
        bmi = calculate_bmi(weight, height)
        category = classify_bmi(bmi)

        # Display results
        print(f"\nYour BMI is: {bmi:.2f}")
        print(f"Category: {category}")

    except ValueError:
        print("Error: Please enter valid numerical values for weight and height.")

if __name__ == "__main__":
    main()
