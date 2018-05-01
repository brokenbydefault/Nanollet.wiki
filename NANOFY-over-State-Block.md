The Nanofy is one way to verify if the user signed one document, or any arbitrary data, using the Nano. The way that is done is using the hash of the document as the public-key, in this case we know that the user signed this document.

If we just use the document-hash as the public-key, we can’t distinguish one signature of file and one financial transaction, since both have same structure. Nevertheless, we need to ensure that the user want to sign, instead of sending funds, without this property one bad guy can craft the address and persuade the victim to send one payment, now this guy could have one valid signature.

Because of the structure of the Nano, we can’t have any global state or central blockchain itself. Consequently, we need to develop one easy way to track all transactions that is one signature, in that way we could, with minimum effort verify the signature and find them.

Funds sent to the address (even FlagBlock or SigBlock) cannot been retrived.

#### Goals:

The main goals of NANOFY are described below.

- Easy to teach the verifier.

	The verification process should be easier as possible, even for non-technical user, these who don’t understand cryptography or programming. We need to remove room for misunderstand and wrong implementation, at same time keeping it secure.

- Decentralized.

	The signatures should be public-accessible and decentralized, we can’t trust in one single point. However, for convenience it totally possible to have some sort of “Block Explorer”, that allow us to verify the data, but the user should have the ability to verify themselves.

- Protection against forge of the signature.

	Firstly, the Nanofy should only support secure signatures schemes, such as the Ed25519, which is also used in the Nano. The Nanofy should have protection to prevent someone to persuade another to sign unwanted data. The user should confirm the signature of the data, making transactions and signatures distinguishable and noticeable by the user.

#### Flaws and cons:

Since we are signing the hash of file, instead of the file itself, the security is relying on Blake2. If Blake2 is broken, allowing one attacker to collide the hash with non-negligible change, the Nanofy can’t distinct the signatures. We can't sign the file, rather than the hash, because the size of the signature. However, this issue affects also the Nano itself, since them also don’t sign the message, they sign the hash of the block.

Because of the lack of global state in the Nano, it’s not possible to define who sign the content first, which means that two users, or even more, can sign the same content and we can’t say who was the first signer. In some cases, it can be one issue, for those cases we have other version of Nanofy.

# Signature

The signature process has three steps, the *SigBlock* and the *FlagBlock* and the *PreviousBlock`, which are described below, all blocks MUST be "state-block".

### SigBlock:

The SigBlock contains the hash of the file that is intended to be signed,

#### Block:

| Field | Value |
|-|-|
| type | `state` |
| account | *account* |
| previous | *hash of previous block* |
| representative | *representative* |
| balance | *currently balance* - 1 RAW|
| link | `Blake2b(size = 32, message = file)`|
| work | `BigEndian(nonce)` that `nonce` meets `LitleEndian( Blake2b(size = 8, message = nonce \|\| previous) ) > 18446743798831644672`
| signature |  `Ed25519(key, message = Blake2b(32, prefix \|\| account \|\| previous \|\| representative \|\| balance \|\| link))` |

This block have the `destination` using the hash of the file as public-key, the hash used is the Blake2b with 32 bytes. The `balance` ins't checked, you can send more than 1 RAW, however the *FlagBlock* has fixed ammount.

### FlagBlock:

The FlagBlock is intended for two things, the first one is confirming that the users sign the file, which makes possible to identify that isn’t a common transaction. However, it also makes way easier to track all signatures, since you only need to track only one address, or few address.

#### Addresses format

##### Public-Key:

The Nanofy uses one specific address, which nobody hands the private-key. The base-public-key is always:

    5114ab7c6ad0d6c314c5c28e36b08a650ad42b40000000000000000000000000

The address represents:

    HUMAN_TEXT || PADDING || VERSION

The most important part of the address is the version, the version are the last 8 bytes of the address, currently the only version is the `0x0000000000000001`.

##### Address:

Once you have crafted the Public-Key, with the correct version, them you can encode this public-key as one address, the address should be `	xrb_1nanofy8on8preceding8transaction11111111411111111111pqdyc8af` for the version `0x0000000000000001`

#### Block:

| Field | Value |
|-|-|
| type | `state` |
| account | *account* |
| previous | *hash of **SigBlock*** |
| representative | *representative* |
| balance | *currently balance* - 1 RAW|
| link | `xrb_1nanofy8on8preceding8transaction11111111411111111111pqdyc8af` |
| work | `BigEndian(nonce)` that `nonce` meets `LitleEndian( Blake2b(size = 8, message = nonce \|\| previous) ) > 18446743798831644672`
| signature |  `Ed25519(key, message = Blake2b(32, prefix \|\| account \|\| previous \|\| representative \|\| balance \|\| link))` |

This block have the `link` fixed of each version. The `balance`, in this case, need to be 1 RAW, the amount should be verified.

**To prevent any kind of fork between the operation, make sure to broadcast both blocks together, the FlagBlock should be always after the SigBlock.**


### PreviousBlock

In order to ensure that the user already use the State-Block we need the block before the SigBlock. The PreviousBlocks is the block before the SigBlock, which must be a state-block. The "PreviousBlock" is a common block, without any specification.

# Verification

The verification process has two main phases, one to retrieve the block and another to verify if this block is valid. These phases may be performs together, since to get the block you may need to verify other blocks.

### Search:

The send block is chaotic, since it includes the previous block and the amount, which makes unpredictable to find directly using only the address and the file. Because of that you may need to search tough multiples blocks and verify each one, having multiples ways to do that.

#### Searching by the signer-chain

If you have the specific public-key and the file you can verify each block on the signer chain, until find one FlagBlock, once you find you can compare the destination of the previous block and check if it is valid or not, if not continue to follow the chain.

#### Searching by the file-pending  
  
If you have the specific public-key and the file you can verify each block that are pending in the account of the hash of the file. Them you need to search for some block that the sender was private key, but also you need the position of the block in the signer-chain, in that way you can get the FlagBlock, because it should be the next block.

#### Searching by the flag

Either if you have the content or not: this method is applicable. You can watch the address (i.e. ` 	xrb_1nanofy8on8preceding8transaction11111111411111111111pqdyc8af`), them you follow the “previous” block and in this previous block compare the destination with the file that you may have.

### Validation:

When you have two blocks, that you are assume that is one signature, you can verify if it’s one valid Nanofy transaction, you need to do the following steps:

 1. Compare the `Link` address in FlagBlock.

    Check if the address of the FlagBlock meets this version.
    
 2. Compare the signature of both transactions. 
  
    Both blocks should be signed by the same key, so the same user that
    send the SigBlock is the same that sent the FlagBlock.
    
3.  Compare the type of the block.

    All three blocks MUST BE one “state-block”.
   
4.  Compare the previous in the FlagBlock, SigBlock, PreviousBlock hash.

    The hash of the SigBlock must be in the Previous on FlagBlock. The hash of PreviousBlock must be the hash of SigBlock.
    
5.  Compare the balance in the FlagBlock and SigBlock.

    The balance of the FlagBlock must be only 1 RAW less than the
    balance of the SigBlock. The balance of the SigBlock must be only 1 RAW less than balance of PreviousBlock.
    
6. Compare the destination in the SigBlock.

    If you have the file, or area intend to confirm for one specific
    hash, you need to compare this hash with the destination of the
    SigBlock.