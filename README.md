# Password-Generator-
import secrets
import string

def generate_password(length=12):
    if length < 4:
        raise ValueError("Password length must be at least 4 characters.")

    letters = string.ascii_letters
    digits = string.digits
    symbols = string.punctuation

    # Ensure password contains at least one of each type
    password_chars = [
        secrets.choice(letters),
        secrets.choice(digits),
        secrets.choice(symbols),
        secrets.choice(letters + digits + symbols)
    ]

    # Fill the rest with random characters
    all_chars = letters + digits + symbols
    password_chars += [secrets.choice(all_chars) for _ in range(length - 4)]

    # Shuffle the characters
    secrets.SystemRandom().shuffle(password_chars)

    return ''.join(password_chars)


if __name__ == "__main__":
    length = int(input("Enter the desired password length: "))
    print("Generated Password:", generate_password(length))
