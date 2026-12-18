# Crackme 01 - Password Check

By Bwalya

## What I Built
A tiny Python program that asks for a password.
It does not store the password as plain text.
It stores the password as ASCII numbers: [66, 119, 97, 108, 121, 97]

When you type a password, it compares each letter you typed
to each secret number, one by one.

If all letters match, it prints: Good Girl! Door open.
If any letter does not match, it prints: Wrong. Try again.

## How It Works - In Assembly Words
This Python is doing the same thing Assembly does in a real binary:

1. CALL check_password - go ask the guard
2. CMP - compare my letter to the secret number
   In Python: `if ord(user_input[i]) != secret[i]`
3. JNE wrong - jump if not equal, go to Wrong
   In Python: `return False`
4. JE good_boy - jump if equal, go to success
   In Python: `return True`
5. TEST eax, eax - was the answer yes or no?

## How I Cracked It
I did not guess the password. I read the secret numbers in the code
and decoded them from ASCII.

ASCII phonebook:
- Uppercase A-Z = 65 to 90
- Lowercase a-z = 97 to 122

Decoding:
- 66 = B (uppercase, because 65 = A)
- 119 = w (lowercase)
- 97 = a (first lowercase letter)
- 108 = l
- 121 = y
- 97 = a

Password is: Bwalya

Case matters. `bwalya` with a small b fails, because
CMP is exact. B (66) is not the same as b (98).

## Proof It Works
```
Enter password: Bwalya
Good Girl! Door open.
(program exited with code: 0)
```

<img width="1610" height="812" alt="38150" src="https://github.com/user-attachments/assets/8890751c-cd36-465f-a122-ddb0130bf880" />

Exit code 0 in Linux means success, no errors.

## What I Learned
1. Programs do not need to store the real password to check it.
   They can store numbers and compare.
2. If I can read those numbers in the code, I can reverse
   the password without guessing.
3. Geany was trying to run `python` but Linux uses `python3`.
   I fixed it by running in terminal: `python3 crackme01.py`
4. Uppercase and lowercase are different numbers in ASCII.

## Next
Crackme 02 will scramble the secret with XOR,
so it is not plain ASCII anymore. I will have to
learn XOR to unscramble it.

