import random
import string

print("===== PASSWORD GENERATOR =====")

length = int(input("Enter password length: "))

characters = string.ascii_letters + string.digits + string.punctuation

password = ''.join(random.choice(characters) for i in range(length))

print("Your Generated Password is:", password)

if length <= 0:
    print("Please enter a valid password length!")
    exit()

length = int(input("Enter password length: "))

if length <= 0:
    print("Please enter a valid password length!")
    exit()

# Password Generator

This is a simple Python project.

## Features
- Generate random passwords
- Choose password length
- Use letters, numbers and symbols

## Technology
Python