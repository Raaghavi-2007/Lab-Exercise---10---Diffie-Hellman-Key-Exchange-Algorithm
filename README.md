# Lab-Exercise---10---Diffie-Hellman-Key-Exchange-Algorithm

# Aim:
To Implement Diffie Hellman Key Exchange Algorithm.

# Procedure:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number (p) and a primitive root (g) (both are public values).

3. Key Exchange Process:
- Each party selects a private key and calculates their public key using the formula (g^private key) mod p.
- Each party then shares their public key with the other.
4. Secret Key Computation:
- Each party computes the shared secret key using the received public key and their own private key.
5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.
  
# Program:
```
P = 23     
G = 5      

a = 6

b = 15

A = (G ** a) % P
B = (G ** b) % P

print("Alice's Public Key:", A)
print("Bob's Public Key:", B)

key_Alice = (B ** a) % P
key_Bob = (A ** b) % P

print("Alice's Shared Secret Key:", key_Alice)
print("Bob's Shared Secret Key:", key_Bob)

if key_Alice == key_Bob:
    print("Key Exchange Successful!")
else:
    print("Key Exchange Failed!")
```
# Output:

<img width="1920" height="1080" alt="Screenshot (246)" src="https://github.com/user-attachments/assets/52c7b970-249c-4670-b9cc-653c90ea9427" />
<img width="1920" height="1080" alt="Screenshot (247)" src="https://github.com/user-attachments/assets/ce49a84c-ddb9-4fb7-90cd-f8f3dab35e74" />

# Result:
The program is executed successfully.
