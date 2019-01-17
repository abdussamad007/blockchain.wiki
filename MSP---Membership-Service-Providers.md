MSP provides the mechanism to identify the users in the blockchain network who are going to be transacting on the blockchain.
   * The identity is implemented by the digital certificate. 
   * User is going to use this digital certificate to signed the transactions and submit them to the blockchain.

**Q What that digital sign signifies?**
Ans- 1.  It signifies that the user who has submitted the digitally signed transaction to the block is a legitimate user.
   
2. The user has the access privilege (read, write, query etc.) on the blockchain for the transactions they are performing.
 
**Q. Who provide the certificate to the users?**
Ans- Hyperledger Fabrics implements a certificate authority, so this is the Fabric CA(certificate authority).

Certificate authority states that this 'public key' is belongs to this users say Mr. Adam Smith and the user has this following attributes and so on.

Also there is a 'private key' associated with the certificate which is secret to the user and nobody on earth knows it except you. Your 'private key' is used as your digital signature.

And this Public, Private key pair is used to authenticate a user in Blockchian.


Certificate Authority is a pluggable module so one can use the Fabric-CA or any other external module.

This certificate is similar to the one we use for the secure http connection for https. so you can explore how this certificates are implemented.
There are many external organisation (e.g https://www.globalsign.com) who provide the certificates.

Node SDK is to interact with Hyperledger Fabric CA . A separate **NODE JS **package is provided, fabric-ca-client, to interact with the fabric-ca to manage user certificates.
For application developer documentations, please visit https://fabric-sdk-node.github.io/