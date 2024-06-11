Welcome to the PWGEN wiki!

`import random
import string

def generate_password(length):
    lower = string.ascii_lowercase
    upper = string.ascii_uppercase
    num = string.digits
    symbols = string.punctuation
    all = lower + upper + num + symbols
    return "".join(random.sample(all, length))

def main():
    print('hello, Welcome to Password generator!')
    print('Alt Version Created by Nora')

    while True:
        try:
            length = int(input("Enter password length: "))
            password = generate_password(length)
            print(password)
        except ValueError:
            print("Only numbers are allowed.")
            continue

        response = input("Would you like to generate another one? (yes/no): ").lower()
        if response in ["yes", "y", "yes", "ye"]:
            print()
        elif response in ["no", "n", "no", "non"]:
            print("Nora's PW Generator V0.1")
            print("exiting...")
            break
        else:
            print("Only 'yes' or 'no' is allowed.")

if __name__ == "__main__":
    main()`

Added missing cases: I've added the uppercase versions of "yes" and "no" to the conditional statements, so users can enter "yes", "Yes", "YES", "y", "Y", "no", "No", "NO", "n", or "N".
Consolidated conditions: I've combined the conditions using in operator to make the code more concise and readable.
 Removed redundant code: I've removed the unnecessary print() statements and condensed the logic to make the code more efficient.
