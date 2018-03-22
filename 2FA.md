
> STATUS: Not implement yet
> 
> REASON: Need to create one mobile app to handle this protocol.

Today became very common to use two-factor authentication, that feature is useful and powerful to prevent unauthorized access. The 2FA is not secure as the multi-signature, which is already native available in most cryptocurrencies, but not in Nano.

Everything described here can be applied not only using the smartphone, but for convince we will consider that the “2FA-SEED” will be always stored in the smartphone. In this way, the “computer” will be consider as who that receives the 2FA.

The computer and the smartphone will transmit the key using one ephemeral-key, the computer will generate one random X25519 key each time that the user need to access. This key will be used to encrypt the key, using ChaCha20-Poly1305. The encrypted key can be transmitted online, it will give a better user experience.

When the server have the encrypted key, they should decrypt and use that in the derivation of the password, exploring the `additional data`, which is the Leyed Hashing with the SEEFY.

### Goals:

- Having only the SEEDFY/PASSWORD don’t grant access to the funds.

  The “2FA” need to ensure that only who holds all the information (SEEDFY, PASSWORD and 2FA) can access the funds. 
No server or man-in-the-middle could have advantage to guess the 2FA

- The “2FA” should be transmitted in a way that the server (or unauthorized listener) couldn’t guess the value of the 2FA

  The server will exist one to be easy used. The attacker couldn’t be capable to replay-attack, by storing one message and use in some point in future, when him has access to the SEEDFY/PASSWORD. 

- No secret-key can be permanent-storage at the computer.

   The “2FA” should not store any secret-key on other device than the smartphone. If one unauthorized user gets access to the folder, this folder doesn’t have the 2FA. Modification of the binary itself still possible e out-site of the scope.


**Flaws and cons:**

The signature operation will occur in one single device, since the lack of multi-signatures by the Nano. If someone could do malicious changes in the software, the wallet on the computer, they could change the entire behavior and generate one valid signature. It can only be address with multi-sig, since in this case both devices should be compromised.

**If you lose your 2FA is the same of losing your password, you can’t recover, except if you have the copy of “2FA-SEED”.**

# 2FA-SEED:
The 2FA-SEED is basically 32 bytes array, uniform random generated. This key need to be storage at the device, losing it will lose the access to the account. This will be used to create the 2FA and the Ed25519.

# Transmission and agreement:
The computer need to generate one temporary X25519 key, then send it (using QR Code) to the smartphone. The smartphone need to create one new random X25519 key, then create the shared-key, using the public-key of the computer ant private-key/public-key of the smartphone.

    | A:X25519 | -----------> SHARED-KEY <------- | B:X25519 |
This shared-key will be only known until the devices holds the ephemeral-key. The shared-key will be used to encrypt the 2FA-SEED. 

    ENCTRYPTED-SEED = ENC(key = SHARED-KEY, nonce = HASH(A:X25519pk || B:X25519pk), message = 2FA)
The mobile device will sign the Encrypted-Seed and concatenate with the current time, finally send to the compute. It’s safely transmits the data over the internet, the server can’t guess the real value, the replay-attack can’t be done since the X25519 keys have short-live, also the nonce will have the hash of both public-keys concatenated.

# Derivation and verification:

The computer needs to check the Ed25519 signature is valid. If it’s the first time that key is used, the computer should prompt the user if they want to trust in this key. After that any request that is not signed with this key is invalid.

If the signature is valid, them you create the SALT of the KDF, [explained here](https://github.com/BrokenByDefault/Nanollet/wiki/SEEDFY).

    SALT = Blake2b(size = 32, key = SEED, message = 2FA)

When use this SALT in the Argon2, following the SEEDFY construction.  


