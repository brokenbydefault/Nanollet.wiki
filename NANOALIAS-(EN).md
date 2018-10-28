
> **The translation is ongoing and pending for review!**

O NanoAlias offer a way to create one alias on-chain, it's removes trust on third-parties: relying on dPoS. Using the NanoAlias theuser can send coins using **@nanollet**, rather than **xrb_3tz9pdfskx934ce36cf6h17uspp4hzsamr5hk7u1wd6em1gfsnb618hfsafc**.

## Related:

- [OpenCAP](https://github.com/opencap/protocol): This protocol is very similar to e-mail, the user can choose the "provider" (such as ogdolo.com) and create the alias using their service. 

   > NanoAlias don't relies on third-party authorities, rather than the Blockchain, relying only on dPoS. The OpenCAP is highly dependent on TLS, where the security is based on many Certificated Authorities, and depend on DNSSEC, which nobody uses in fact.

- [Nanode Alias](https://www.reddit.com/r/nanocurrency/comments/7wwb46/introducing_nanode_alias_a_personal_name_for_your/): This service was provided by Nanode and developed by Nanode. 
    > O NanoAlias isn't centralized, only need the dPoS from Nano. The Nanode Alias don't provide any way to audit or track the alias for any change. The Nanode alias can be replaced arbitrary from Nanode, and it's a paid service.


## Goals:

- **The alias must be unique:**

  The same alias can't be assigning to multiples address at same time. The alias must be unique in all blockchain and must pointer to a single address.

- **The alias can't be changed or updated:**

   The alias can't be changed by others arbitrary, also the owner can't reassign the alias for another address. If the alias was changed its a consequence of the consensus of dPoS.

## Limitations, cons and flaws:

This system relies only on the consensus from the dPoS. It doesn't provide a cryptographic proof of the owner, because the secret key is known publicly. It's possible that other users try to change the alias, the dPoS must decides which version of the Open must remain on the network, a similar behavior of a fork solution.

Because the secret-key is known, other users can make a spam on the alias, it will make a little bit harder to find the Open-Block. For Light-Node, is not possible consider the biggest signature-valid chain as the valid one.

## Overview:

The user creates an address using the alias name. For instance, if they want the "nanollet" alias, the user will create the **public key** using the **secret key** as `Ed25519(key = 5BitASCII(“nanollet”))`.

After, the user must send 1 RAW to this public key, the user must send the payment using the address that him want to be named. The **secret key** of the alias, created before, will be used to signs a Open-Block, this block must have a representative of `xrb_3this7is7an7a1ias33333333333333333333333333333333333x9bet1jy`, for easier recognition.

The Open-Block can't be replaced or have more than one Open-Block for account, except if the network consensus agree if that change.

If the use want to make a payment for a alias him do the same steps. First, creates the alias **secret key** using  `Ed25519(key = 5BitASCII(“nanollet”))` and getting all the blocks for that **public key**, until found the Open.  Once have a valid Open-Block the wallet should get the block in the "Link" field (which is the block that sent the payment), then get the "Account" field of that block. So, the result will be the public key of the account that sent the payment for the creation of the alias.

## Register:

1.	The user chooses the alias, that can only be composed by the following charactere: `.`, `_`, `-` e `a-z` and can't be registered before.
    > For instance, the user chooses: “nanollet”.

2.	The wallet will encode the alias using the 5Bit-ASCII, described below.
    > The encoding of “nanollet” is `0x892327BD17`
3.	The wallet uses this result to create secret key, padding if null-byte until reach 32 bytes.
    > Secret key of “nanollet” is `0x892327BD17000000000000000000000000000000000000000000000000000000` and the public key is `0xC839673F7CBBDE7118A18E6860D6CAEA877B90D3A9C6963AF3992168855F35F3`.
4.	The user must send a payment of 1 RAW to the respective public key, using the address that will be named with the alias.
    > The `xrb_3tz9pdfskx934ce36cf6h17uspp4hzsamr5hk7u1wd6em1gfsnb618hfsafc` sends a 1 RAW to `0xC839673F7CBBDE7118A18E6860D6CAEA877B90D3A9C6963AF3992168855F35F3`.
5.	The secret key of the alias is used to create a Open-Block.
    >  The alias creates an Open-Block using that recently payment as a "Link". This block must have a representative of `xrb_3this7is7an7a1ias33333333333333333333333333333333333x9bet1jy`.
6.	O alias is registered!
    > It's recommended that the alias refunds the 1 RAW to the user.

## Search:

1.	The user ender the alias that which send the payment.
    > For instance: @nanollet.

2.	The wallet removes the "@" and encode the alias using 5Bit-ASCII, described above for more details.
    > The encoding of "nanollet" is 0x892327BD17

3.	The wallet uses this result to create secret key, padding if null-byte until reach 32 bytes.
    > The Secret Key of “nanollet” is `0x892327BD17000000000000000000000000000000000000000000000000000000` and the Public Key is `0xC839673F7CBBDE7118A18E6860D6CAEA877B90D3A9C6963AF3992168855F35F3`.

4.	The wallet gets all blocks using the public key, until find the valid Open-Block.
    > Must get all the blocks and find the Open-Block, requesting votes for confirmation, if needed. In this case the block is [`0xED2E820762019C8AFFBBD6FD37B906A406E6DFCEF5DF30563B647AA876E3AE5E`](https://www.nanode.co/block/ED2E820762019C8AFFBBD6FD37B906A406E6DFCEF5DF30563B647AA876E3AE5E).
5.	The wallet gets the block using the hash in the "Link" field of the Open-Block.
    > The wallet gets the blocks pointed in the "Link" field. In this case is [`0xA530B7382BCBA83131163B5FA3F99E30CEECD4F2094CA1AE7A3B9B3620DF76D4`](https://www.nanode.co/block/A530B7382BCBA83131163B5FA3F99E30CEECD4F2094CA1AE7A3B9B3620DF76D4).
6.	Done! We have the address of the alias by looking the "Account" field in this block.
    > The block, got in the step 5, have the “Account” field. This field is the account that sent the payment and is the owner of the alias. In this case is `xrb_3tz9pdfskx934ce36cf6h17uspp4hzsamr5hk7u1wd6em1gfsnb618hfsafc`.

***

# 5Bit-ASCII:

O apelido usa apenas 5bit por caractere, isto permite que o apelido tenha até 51 caracteres, ocupando os mesmos 32 bytes usados para a chave privada. Isto também restringe o número de caracteres que podem ser utilizados, evitando caracteres que são parecidos.

| CHAR  |     ASCII      |    5BIT    |
|-------|----------------|------------|
| NULL  |  0  (00000000) | 0  (00000) |
| -     | 45  (00101101) | 1  (00001) |
| .     | 46  (00101110) | 2  (00010) |
| _     | 95  (01011111) | 3  (00011) |
| a     | 97  (01100001) | 4  (00100) |
| b     | 98  (01100010) | 5  (00101) |
| c     | 99  (01100011) | 6  (00110) |
| d     | 100 (01100100) | 7  (00111) |
| e     | 101 (01100101) | 8  (01000) |
| f     | 102 (01100110) | 9  (01001) |
| g     | 103 (01100111) | 10 (01010) |
| h     | 104 (01101000) | 11 (01011) |
| i     | 105 (01101001) | 12 (01100) |
| j     | 106 (01101010) | 13 (01101) |
| k     | 107 (01101011) | 14 (01110) |
| l     | 108 (01101100) | 15 (01111) |
| m     | 109 (01101101) | 16 (10000) |
| n     | 110 (01101110) | 17 (10001) |
| o     | 111 (01101111) | 18 (10010) |
| p     | 112 (01110000) | 19 (10011) |
| q     | 113 (01110001) | 20 (10100) |
| r     | 114 (01110010) | 21 (10101) |
| s     | 115 (01110011) | 22 (10110) |
| t     | 116 (01110100) | 23 (10111) |
| u     | 117 (01110101) | 24 (11000) |
| v     | 118 (01110110) | 25 (11001) |
| w     | 119 (01110111) | 26 (11010) |
| x     | 120 (01111000) | 27 (11011) |
| y     | 121 (01111001) | 28 (11100) |
| z     | 122 (01111010) | 29 (11101) |


