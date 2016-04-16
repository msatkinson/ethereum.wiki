###Goal: Publish My monthly energy usage to my preferred list of energy suppliers and let them bid for my contract 

####Challenges
* Discovery: How do the energy provides discover my contract and bid?
* Identity: How should my preferred list of energy suppliers be identified?

#####Challenge: Identity
The proposed solution to this challenge is to obtain the public key for each vendor from their associated website digital certificate.

*Example: http://flowenergy.co.uk*

[Flow Energy's](http://flowenergy.co.uk) address is not protected by [SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security). To find the public key, use the secured login page: https://your.flowenergy.uk.com/. A browser will provide access to the public key information. In chrome, right click on the green padlock next the the https address, select Connection | Certificate Information | Details | scroll down to Subject Public Key Info:

```
Public Key Algorithm: PKCS #1 RSA Encryption
Public Key:
Modulus (2048 bits):
  E3 27 14 D9 47 A0 16 9A 9F B3 B1 B3 3A AC 3A 0F
64 FC 85 81 8B F5 7E AD 2C 4D E7 4E 11 AD D8 E6
F2 44 46 A0 62 1B 3E 24 48 06 73 88 86 E4 13 10
0D 03 41 2F 8E 01 ED F0 35 42 09 3F 07 CB AA 23
61 BC CB A3 88 37 A0 2B BC AF 84 07 2B E2 03 7F
64 57 53 B0 B0 8A 80 9B F4 69 A8 E1 40 BE 8D B2
E8 C6 18 24 F6 45 B6 7A 06 0F 00 C5 C6 CA 5B 1B
39 55 21 9D DA 4A 05 D3 82 D9 CC 5A DC E0 FE E6
5A F9 9E 80 F5 A4 E6 9D EA 1F CC 1A 77 8E 36 08
6A 56 BE 27 F5 51 F1 AD C8 11 72 40 F5 35 B5 A1
6B E6 9F 7A 99 16 A0 CA 0F 50 34 1F E1 C9 85 8E
44 5C 08 46 32 49 A9 4A FC 80 03 A6 44 64 2D E3
EA 9C 8D 60 68 C8 7E FC B6 83 AE 9E A0 13 C1 09
82 BF 3A 9F BF 5D 98 AD 89 3B C9 26 D3 CE 94 20
A2 D3 FD 8F 26 35 60 02 2B 45 ED 52 32 24 D2 52
8F 41 D6 66 DD 47 2D C0 49 48 0E CA 1A 21 20 63

  Public Exponent (24 bits):
  01 00 01
```

