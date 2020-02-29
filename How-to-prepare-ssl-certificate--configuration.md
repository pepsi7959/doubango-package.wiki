# Prepare SSL-Certificate
  doubango config requires certificate in `.pem` format

### Prerequisite Files
  - PKCS#12 or
  - private key
  - Certificate
  - Full-chain Certificate (--including Intermediate and root CA)

>Note: Certificate format depends on SSL Provider. 

### 1.[optional] In case you `don't` have a PKCS#12 file, you have to generate it first.

  ```bash
  # Converting from certificates to PKCS#12 or PFX format
  openssl pkcs12 -export -out certificate.pfx -inkey privateKey.key -in certificate.crt -certfile fullchain.crt
  ```

  after that, you will get the `certificate.pfx` to further convert to the `.pem`

### 2. Converting `pkcs#12` or `.pfx` to the `.pem`
  ```bash
  # generate certificate in .pem format
  openssl pkcs12 -in certificate.pfx -out cert.pem -clcerts -nokeys

  # generate private key in .per format
  openssl pkcs12 -in certificate.pfx -out private.pem -nocerts -nodes

  # cert.pem includes intermediate CA and root CA. therefore, it is equivalent to full-chain CA
  cp cert.pem fullchain.pem

  # get rid of intermediate ca and root ca by deleting them in `cert.pem`.
  ```

### 3. set config of doubango

  ```
  <ssl-certificates>
    .../private.pem;
    .../cert.pem;
    .../fullchain.pem;
    no
  </ssl-certificates>
  ```

----

references:

  - https://www.ssl.com/how-to/create-a-pfx-p12-certificate-file-using-openssl/
  - https://stackoverflow.com/questions/15144046/converting-pkcs12-certificate-into-pem-using-openssl
