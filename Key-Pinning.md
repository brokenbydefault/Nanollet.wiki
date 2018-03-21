For secure reasons the Nanollet use the Key Pinning, it means that the connection will only be accepted if the server has the same expected key. The website and the executable software have the Key Pining by default. 

It’s very useful when the user still trusting in one rogue CA, we already see many problems with CA, like WoSign and recently the problem related with Symantec. We trust in too many authorities, there’s no reason in trust in all them. The Key-Pinning will only trust in one unique key, not even relying in one CA. 

Because the connection is stricted to one key, you should change the key if don’t want to use your server. You can change it [here](https://github.com/BrokenByDefault/Nanollet/blob/master/RPC/Connectivity/socket.go#L19-L22).

The hash is exactly `Blake2b(size = 64, message = server_public_key)`. 

_Note that the same applies for the server, which uses the HPKP._