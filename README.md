
# Lab-Exercises---11---Elliptic-Curve-Cryptography

# AIM
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)
## PROCEDURE

1.Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2.Initialization: • Select an elliptic curve equation (y^2 = x^3 + ax + b) with parameters (a) and (b), along with a large prime (p) (defining the finite field). • Choose a base point (G) on the curve, which will be used for generating public keys.


3.Key Generation: • Each party selects a private key (d) (a random integer). • Calculate the public key as (Q = d (\times ) G) (using elliptic curve point multiplication).


4.Encryption and Decryption: • Encryption: The sender uses the recipient's public key and the base point (G) to encode the message. • Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.


5.Security: ECC's security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.


## PROGRAM
```
# Elliptic Curve Cryptography (ECC)
# Educational example

# Curve equation: y^2 = x^3 + ax + b (mod p)

p = 17
a = 2
b = 2

# Generator point
G = (5, 1)

# Point addition function
def point_add(P, Q):

    if P is None:
        return Q

    if Q is None:
        return P

    x1, y1 = P
    x2, y2 = Q

    # Point and its inverse
    if x1 == x2 and (y1 + y2) % p == 0:
        return None

    # Calculate slope
    if P == Q:
        m = ((3*x1*x1 + a) * pow(2*y1, -1, p)) % p
    else:
        m = ((y2-y1) * pow((x2-x1) % p, -1, p)) % p

    # Calculate new point
    x3 = (m*m - x1 - x2) % p
    y3 = (m*(x1-x3) - y1) % p

    return (x3, y3)

# Point multiplication function
def point_multiply(k, P):

    result = None
    current = P

    while k > 0:
        if k % 2 == 1:
            result = point_add(result, current)

        current = point_add(current, current)
        k = k // 2

    return result

# ECC Key Generation

private_key = 7

public_key = point_multiply(private_key, G)

print("Private Key:", private_key)
print("Public Key:", public_key)

# Shared secret calculation example
alice_private = 5
bob_private = 7

alice_public = point_multiply(alice_private, G)
bob_public = point_multiply(bob_private, G)

alice_shared = point_multiply(alice_private, bob_public)
bob_shared = point_multiply(bob_private, alice_public)

print("Alice Public Key:", alice_public)
print("Bob Public Key:", bob_public)

print("Alice Shared Key:", alice_shared)
print("Bob Shared Key:", bob_shared)

if alice_shared == bob_shared:
    print("ECC Key Exchange Successful!")
```
# OUTPUT
<img width="1917" height="633" alt="image" src="https://github.com/user-attachments/assets/435d4797-5833-469a-8d72-75d42d64cfd7" />


# RESULT
The program run successfully.
