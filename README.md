# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <stdio.h>

int main()
{
    int p, g, a, b, x, y, ka, kb;

    printf("Enter prime number (p): ");
    scanf("%d", &p);

    printf("Enter primitive root (g): ");
    scanf("%d", &g);

    printf("Enter private key of Alice: ");
    scanf("%d", &a);

    printf("Enter private key of Bob: ");
    scanf("%d", &b);

    // Alice's public key
    x = 1;
    for(int i = 0; i < a; i++)
        x = (x * g) % p;

    // Bob's public key
    y = 1;
    for(int i = 0; i < b; i++)
        y = (y * g) % p;

    // Shared secret keys
    ka = 1;
    for(int i = 0; i < a; i++)
        ka = (ka * y) % p;

    kb = 1;
    for(int i = 0; i < b; i++)
        kb = (kb * x) % p;

    printf("\nAlice's Public Key: %d", x);
    printf("\nBob's Public Key: %d", y);
    printf("\nAlice's Shared Key: %d", ka);
    printf("\nBob's Shared Key: %d", kb);

    return 0;
}
```

## Output:
```
Enter prime number (p): 23
Enter primitive root (g): 5
Enter private key of Alice: 6
Enter private key of Bob: 15

Alice's Public Key: 8
Bob's Public Key: 19
Alice's Shared Key: 2
Bob's Shared Key: 2
```
<img width="487" height="502" alt="image" src="https://github.com/user-attachments/assets/57d35d6b-2dd4-4b66-a58b-87db1d8bc2fd" />


## Result:
  The program is executed successfully

