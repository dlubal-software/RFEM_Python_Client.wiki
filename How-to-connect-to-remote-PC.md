Much of our development involved testing on localhost i.e. RFEM and the Client are located side-by-side on one computer. Althought this is valid scenario, we aim to enable Client to communicate with RFEM on remote PC. Now, it is possible. 

To make it possible follow these steps:

1. Install OpenSSL or other software to create your own certificate on the server to have a secure connection.
2. Go to "System Enviroment Variables" and add the bin-path of the OpenSSL folder to path.

![env](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/f985464c-47c0-4343-9447-2aa846e86e81)

3. Create a folder on C: drive where you store the attached .ext-file. Change the IP-address in the file to the IP-address of your server. 
![ssl](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/e8e7af79-f865-4515-b01b-ec002e76383a)

4. Run Powershell with admin rights and navigate to the path where you saved the .ext-file.

5. Create your custom certificate with the following commands:
* openssl ecparam -genkey -name prime256v1 -out DlubalWebServiceCA.key
* openssl req -new -x509 -days 365 -key DlubalWebServiceCA.key -out DlubalWebServiceCA.crt -subj "<your_company_name> [s.r.o./emailAddress=<your_company_email>](mailto:s.r.o./emailAddress=<your_company_email>)"
* openssl pkcs12 -export -inkey DlubalWebServiceCA.key -in DlubalWebServiceCA.crt -out DlubalWebServiceCA.p12
* set a password

6. Install the certificate on the server with the following commands
* $password = ConvertTo-SecureString -String "YOURPASSWORD_step5c" -AsPlainText -Force
* Import-PfxCertificate -FilePath "DlubalWebserviceCA.p12" -CertStoreLocation Cert:\LocalMachine\root -Password $password
* Test-Certificate -Cert cert:\localmachine\root\047FC7924E143DC9ACAEDEFC3B73A0A7719BE3FC

*If 6c) returns true the certificate was installed correctly.*

7. Generate server certificate with the following commands:
* openssl ecparam -genkey -name prime256v1 -out DlubalWebserviceServer.key
* openssl req -new -key DlubalWebserviceServer.key -out DlubalWebserviceServer.csr -subj "<your_company_name> [s.r.o./emailAddress=<your_company_email>](mailto:s.r.o./emailAddress=<your_company_email>)"
* openssl x509 -req -days 365 -in DlubalWebserviceServer.csr -CA DlubalWebserviceCA.crt -CAkey DlubalWebserviceCA.key -CAcreateserial -out DlubalWebserviceServer.crt -extfile DlubalWebserviceServer.ext -extensions v3_req

8. Open RFEM or RSTAB on Server manually and go to Options -> Settings and Options and enable SSL-protocol.
![options](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/1a2a81e7-34b0-4b63-9359-49d38d02d704)

Choose DlubalWebserviceServer certificate for SSl certificate and DlubalWebserviceServer.key for SSL provate key 
![crt](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/6706c0c7-e6b0-4d3e-9608-e48fdcccb0fb)
![key](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/af33b174-b47b-40d2-a75a-5b45b0929d8f)

9. Go to local PC and modify your connectionsGlobal.py with the right IP, API KEY and certificate.
![image](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/4a98e272-5d4b-4387-8804-e16152eb4a8e)

**Now your local script can connect to a remote PC!**

### Where to find my API Key
Your API key is stored in your extranet. Go to Dlubal website and login. You will be re-directed to your extranet page. If not, here is the url for it:
[Dlubal | Extranet](https://www.dlubal.com/en/extranet/my-account)

Go to My Data --> My User Data

![image](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/db123228-0090-4cc6-a739-deecaddd0c22)

You can find your API Key below under online service identity.

![image](https://github.com/dlubal-software/RFEM_Python_Client/assets/61163577/756beb7f-245c-4487-80a2-34bce9080f06)

If there is no section for online service identity, please contact with us.

#### Happy Coding!