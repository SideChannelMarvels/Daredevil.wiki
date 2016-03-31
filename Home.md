Welcome to the Daredevil wiki!

## Some quick hints:

### AES 128 encryption, attacking first round:

```
algorithm=AES
position=LUT/AES_AFTER_SBOX
round=0
```

### AES 128 decryption, attacking first round:

```
algorithm=AES
position=LUT/AES_AFTER_SBOXINV
round=0
```
Found key is the 10th AES round key. Key scheduling must be reverted to find back the AES key.
