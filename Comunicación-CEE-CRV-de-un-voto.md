# Comunicación CEE-CRV de un voto

Se realiza mediante una petición POST para cada voto emitido, enviando los siguientes campos:

## Campos
* `long` **id_votacion** base de datos común
* `long` **id_cee** base de datos común
* `long` **id_sector** base de datos común
* `long` **id_candidato** base de datos común
* `long` **timestamp** de la emisión del voto por parte del CEE, UTC con precisión de ms
* `long` **nonce** número aleatorio, se devolverá con la respuesta del CRV (ver Generación del nonce)
* `String` **firma** (ver Generación de Firma a partir del Voto)

## Generación de Firma a partir del Voto
```java
private String firma(PrivateKey privateKey, Votacion votacion, CEE cee, Sector sector, Candidato candidato, long timestamp, long nonce) throws NoSuchAlgorithmException, InvalidKeyException, SignatureException
{
	ByteBuffer buffer = ByteBuffer.allocate(48); // total, 48 Byte
	buffer.putLong(votacion.id().getId());       // votación en curso
	buffer.putLong(cee.id().getId());            // cee emisor (1 si solo hay uno)
	buffer.putLong(sector.id().getId());         // sector al que pertenece el votante (ponderación)
	buffer.putLong(candidato.id().getId());      // candidato votado
	buffer.putLong(timestamp);                   // timestamp con precisión de ms
	buffer.putLong(nonce);                       // nonce aleatorio que usamos para confirmar y evitar replays, 64 bit
			
	Signature signature = Signature.getInstance("SHA512withRSA");
	signature.initSign(privateKey);
	signature.update(buffer.array());
	return Base64.encodeBase64String(signature.sign()); // la firma se codifica en base64
}
```

## Generación del nonce
```java
private Long generarNonce() throws NoSuchAlgorithmException
{
	SecureRandom sr = SecureRandom.getInstance("SHA1PRNG");
	return sr.nextLong();
}
```
