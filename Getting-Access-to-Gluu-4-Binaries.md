Hey valued customers!
Since we have moved our assets behind a paywall this is a short step by step process of whats required to get access to the following:

- https://repo.gluu.org
- https://jenkins.gluu.org/maven/org/gluu
- [docker images](https://www.gluu.org/docs/gluu-server/4.5/installation-guide/install-kubernetes/#requirements-for-accessing-docker-images-and-assets)


1. Please open a private [issue](https://support.gluu.org/tickets/add/) with the title `Getting access to the latest Gluu 4.x assets` if not created already. If you do not have a public/private key set please refer to this [article](https://opensource.com/article/21/4/encryption-decryption-openssl) for creating one . It should look like `openssl genrsa -aes128 -out mygluu_access.pem 1024 && openssl rsa -in mygluu_access.pem -pubout > mygluu_publicaccess.pem`.
2. Please upload a public key and attach your email or set of emails that you would like to receive the encrypted file holding your private credentials at. If you are a partner please also attach the list of customers as each will receive their separate credential
3. We will email you  the encrypted file at which you will open using your private key. The command should look something like `openssl rsautl -decrypt -inkey your_private.pem -in private_credentials.enc > private_credentials.txt`
4. You should integrate these private credentials into your pipelines/systems and validate they work.
5. Once you validate the credentials work we will mark the ticket closed. Otherwise, we will continue with supporting you until all your systems are up and running!
