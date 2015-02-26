1 - Download certificate (cert.keystore). https://www.mediafire.com/?r0dw7wmbbj6736s

2 - Place the certificate to {tomee-home}\conf folder.

3 - Open server.xml file, and search for Connector port="8443". Uncomment it.

4 - Add these on the xml block; **keystoreFile="conf\cert.keystore" keystorePass="tomcat"** (JSSE implementation)

5 - Save it, restart the server and go to this link. `<a href="https://localhost:8443/">https://localhost:8443/</a>`

6 - There will be warning for website security certificate, but just make it an exception. This happen because the certificate we are using is not from the Certificate Authority. We need to make request to the CA first to obtain a secure certificate.

7 - To use https, instead of 8080, use 8443.