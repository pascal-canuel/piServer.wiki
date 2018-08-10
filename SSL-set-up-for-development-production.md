# Make your own certificate for development, because you don't want to play around with the real one!

1. Generate a CA private key

```
openssl genrsa -des3 -out CA-PrivateKey.key 2048
```

2. Generate the root certificate

```
openssl req -x509 -new -nodes -key CA-PrivateKey.key -sha256 -days 1825 -out CA-RootCert.pem
```

3. Install the root certificate. Make sure the file has the `.crt` extension

```
sudo cp CA-RootCert.pem /usr/local/share/ca-certificates/CA-RootCert.crt
sudo update-ca-certificates
```

To remove the certificate run

```
sudo update-ca-certificates --fresh
```

4. Generate a site private key 

```
openssl genrsa -out pascalcanuel.com.key 2048
```

5. Generate a csr 

```
openssl req -new -key pascalcanuel.com.key -out pascalcanuel.com.csr
```

6. Create the `pascalcanuel.com.ext` config file

```
 authorityKeyIdentifier=keyid,issuer
 basicConstraints=CA:FALSE
 keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
 subjectAltName = @alt_names

 [alt_names]
 DNS.1 = pascalcanuel.com
 DNS.2 = *.pascalcanuel.com
 ```

7. Generate the site certificate

```
 openssl x509 -req -in pascalcanuel.com.csr -CA CA-RootCert.pem -CAkey CA-PrivateKey.key -CAcreateserial -out pascalcanuel.com.crt -days 1825 -sha256 -extfile pascalcanuel.com.ext
 ```

https://letsencrypt.org/docs/certificates-for-localhost/

# Get a valid certificate for production!

Follow the steps described at this link:
https://pimylifeup.com/raspberry-pi-ssl-lets-encrypt/

# Now go test the configuration of your SSL web server!

https://www.ssllabs.com/ssltest/   

![](/pictures/sslLabsFirstReport.png)
If [Diffie-Hellman](https://weakdh.org/sysadmin.html) key exchange is not enable you will be cap at B. To get a higher result execute this
`openssl dhparam -out dhparams.pem 2048`

For nginx place this on your website config in ` /etc/nginx/sites-enabled/<YOUR_CONFIG>`
```
ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';

ssl_prefer_server_ciphers on;

ssl_dhparam {path to dhparams.pem};
```
And don't forget to reload your configuration file `sudo nginx -s reload`

