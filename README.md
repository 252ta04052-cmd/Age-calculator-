from datetime import datetime

print("=== Age Calculator ===")

birth_year = int(input("Enter your birth year: "))
birth_month = int(input("Enter your birth month (1-12): "))
birth_day = int(input("Enter your birth day: "))

today = datetime.today()

age = today.year - birth_year

if (today.month, today.day) < (birth_month, birth_day):
    age -= 1

print(f"\nYour age is {age} years.")
