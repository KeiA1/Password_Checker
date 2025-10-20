from __future__ import annotations

MIN_LENGTH = 12
GOOD_LENGTH = 16
MAX_LENGTH = 128
SPECIAL_CHARACTERS = {"!", "@", "#", "$", "%"}
MIN_SPECIAL_REQUIRED = 1


def password_length(password: str) -> str:
    """Describe the strength of the password based on its length."""
    length = len(password)

    if length < MIN_LENGTH:
        return "Password is too short"
    if length < GOOD_LENGTH:
        return "Password length is adequate"
    if length <= MAX_LENGTH:
        return "Password length is strong"
    return "Password is too long"


def character_checker(password: str) -> str:
    """Report whether the password includes enough special characters."""
    count = sum(char in SPECIAL_CHARACTERS for char in password)

    if count < MIN_SPECIAL_REQUIRED:
        return "Not enough special characters"
    return "Enough special characters"


def has_repeating_characters(password: str) -> str:
    """Check whether any characters repeat consecutively."""
    for index in range(1, len(password)):
        if password[index] == password[index - 1]:
            return "Password has repeating characters"
    return "Password does not have repeating characters"


def main() -> None:
    password = input("Please enter your password: ")

    results = [
        password_length(password),
        character_checker(password),
        has_repeating_characters(password),
    ]

    print(" | ".join(results))


if __name__ == "__main__":
    main()
