Welcome to the Monopoly wiki!

Comment out the ssl lines in application.properties like so to disable the overkill HTTPS. Spring will automatically use HTTP if these are not specified. Just like it does with port 8080.

\#server.ssl.key-store:monopolycrt.pfx

\#server.ssl.key-store-password:nopass

\#server.ssl.keyStoreType:PKCS12