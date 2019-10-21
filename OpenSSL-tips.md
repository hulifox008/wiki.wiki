## Generate Self-signed certificate using openssl
Generate private key:
```
openssl genrsa -out private.key 1024
```

Generate certificate request:
```
openssl req -new -key private.key  -out cert.csr -subj "/CN=System/OU=DSView/O=Avocent Corp./L=Huntsville/ST=Alabama/C=US"
```

Sign:
```
openssl x509 -req -days 365 -in cert.csr -signkey private.key  -out cert.crt -extfile x509v3_config
```

Convert to pkcs12 format:
```
openssl pkcs12 -export -out cert.p12 -inkey private.key -in cert.crt -certfile cert.crt
```

## Create a CA using OpenSSL