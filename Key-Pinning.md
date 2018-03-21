For secure reasons the Nanollet use the Key Pinning, it means that the connection will only be accepted if the server has the same expected key. The website and the executable software have the Key Pining by default.

If you don’t want to use your server, you need to change the url and the key, [here](https://github.com/BrokenByDefault/Nanollet/blob/master/RPC/Connectivity/socket.go#L19-L22).

The hash is exactly `Blake2b(size = 64, message = server_public_key)`. Note that the same applies for the server, which uses the HPKP.