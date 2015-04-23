# CA: Generando la entidad de certificación

Lo primero, generamos la clave privada RSA (4096 bit)

```
openssl genrsa -out ca.key 4096
```

Acto seguido generamos el certificado CA a partir de la clave privada

```
openssl req -x509 -new -nodes -key ca.key -days 1024 -out ca.pem
```

Tenemos los siguientes archivos:

```
[17:53:42][josi@devcenter ~/tmp/isst]$ ls -lh
-rw-rw-r--  1 josi josi 3,2K abr 23 17:47 ca.key
-rw-rw-r--  1 josi josi 2,0K abr 23 17:49 ca.pem
```

# CEE: Firmando el certificado para el CEE

Generamos su clave privada y creamos una petición de certificado (idealmente se nos envía únicamente la petición)

```
openssl req -new -key cee.key -out cee.csr
openssl req -new -key cee.key -out cee.csr
```

Procedemos a firmar el certificado desde la CA, una vez comprobados sus campos

```
openssl x509 -req -in cee.csr -CA ca.pem -CAkey ca.key -CAcreateserial -out cee.crt
```
 