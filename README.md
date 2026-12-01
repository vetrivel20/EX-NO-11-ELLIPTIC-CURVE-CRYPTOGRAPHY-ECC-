# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

### Name: M.Vetrivel
### Register Number: 212225040487
### Date:01-12-2026

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```

#include <stdio.h>

typedef struct {
    long long x, y;
    int inf;
} Point;

long long p, a, b;

long long mod(long long n)
{
    return (n % p + p) % p;
}

long long inverse(long long n)
{
    long long t = 0, newt = 1;
    long long r = p, newr = mod(n);

    while (newr != 0) {
        long long q = r / newr;
        long long temp = t - q * newt;
        t = newt;
        newt = temp;

        temp = r - q * newr;
        r = newr;
        newr = temp;
    }

    if (r != 1)
        return -1;

    return mod(t);
}

Point add(Point P, Point Q)
{
    Point R;
    long long m, inv;

    if (P.inf) return Q;
    if (Q.inf) return P;

    if (P.x == Q.x && mod(P.y + Q.y) == 0) {
        R.inf = 1;
        return R;
    }

    if (P.x == Q.x && P.y == Q.y)
        inv = inverse(2 * P.y);
    else
        inv = inverse(Q.x - P.x);

    if (inv == -1) {
        R.inf = 1;
        return R;
    }

    if (P.x == Q.x && P.y == Q.y)
        m = mod((3 * P.x * P.x + a) * inv);
    else
        m = mod((Q.y - P.y) * inv);

    R.x = mod(m * m - P.x - Q.x);
    R.y = mod(m * (P.x - R.x) - P.y);
    R.inf = 0;

    return R;
}

Point multiply(long long k, Point P)
{
    Point R = {0, 0, 1};

    while (k > 0) {
        if (k % 2 == 1)
            R = add(R, P);

        P = add(P, P);
        k = k / 2;
    }

    return R;
}

int onCurve(Point P)
{
    if (P.inf) return 1;

    return mod(P.y * P.y) ==
           mod(P.x * P.x * P.x + a * P.x + b);
}

void display(Point P)
{
    if (P.inf)
        printf("Point at Infinity\n");
    else
        printf("(%lld, %lld)\n", P.x, P.y);
}

int main()
{
    Point G, PA, PB, KA, KB;
    long long alice, bob;

    printf("Enter prime number p: ");
    scanf("%lld", &p);

    printf("Enter curve parameters a and b: ");
    scanf("%lld %lld", &a, &b);

    printf("Enter base point coordinates (x y): ");
    scanf("%lld %lld", &G.x, &G.y);
    G.inf = 0;

    printf("Enter Alice's private key: ");
    scanf("%lld", &alice);

    printf("Enter Bob's private key: ");
    scanf("%lld", &bob);

    if (p <= 3 || alice <= 0 || bob <= 0 ||
        !onCurve(G) ||
        mod(4 * a * a * a + 27 * b * b) == 0) {
        printf("Invalid curve or input!\n");
        return 0;
    }

    PA = multiply(alice, G);
    PB = multiply(bob, G);

    KA = multiply(alice, PB);
    KB = multiply(bob, PA);

    printf("\nAlice's Public Key: ");
    display(PA);

    printf("Bob's Public Key: ");
    display(PB);

    printf("\nAlice's Shared Key: ");
    display(KA);

    printf("Bob's Shared Key: ");
    display(KB);

    if (KA.inf == KB.inf &&
        (KA.inf || (KA.x == KB.x && KA.y == KB.y)))
        printf("\nShared keys are equal!\n");
    else
        printf("\nKey exchange failed!\n");

    return 0;
}

```


## Output:
<img width="737" height="383" alt="Screenshot 2026-12-01 142923" src="https://github.com/user-attachments/assets/d8c4094f-9bf0-415f-a423-1890f355af7d" />



## Result:
The program is executed successfully

