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

## Ejemplo de código de envío

```java
/**
 * Realiza una petición HTTP POST al CRV con el voto emitido
 * @param voto emitido por el CEE y firmado
 * @return si la operación tiene éxito
 */
public boolean enviarVoto(Voto voto)
{
    try 
    {
        String encodedData = "";
        encodedData = "id_votacion=" + URLEncoder.encode(String.valueOf(voto.votacion().id().getId()), "UTF-8");
        encodedData += "&id_cee=" + URLEncoder.encode(String.valueOf(voto.cee().id().getId()), "UTF-8");
        encodedData += "&id_sector=" + URLEncoder.encode(String.valueOf(voto.sector().id().getId()), "UTF-8");
        encodedData += "&id_candidato=" + URLEncoder.encode(String.valueOf(voto.candidato().id().getId()), "UTF-8");
        encodedData += "&timestamp=" + URLEncoder.encode(String.valueOf(voto.timestampEmitido()), "UTF-8");
        encodedData += "&nonce=" + URLEncoder.encode(String.valueOf(voto.nonce()), "UTF-8");
        encodedData += "&firma=" + URLEncoder.encode(voto.firma(), "UTF-8");
        
        URL url = new URL("http://" + hostname + ":" + port + "/voto");
        HttpURLConnection connection = (HttpURLConnection) url.openConnection();
        connection.setDoOutput(true);
        connection.setRequestMethod("POST");
        connection.setRequestProperty("Content-Type", "application/x-www-form-urlencoded");
        connection.setRequestProperty("Content-Length", String.valueOf(encodedData.length()));

        OutputStreamWriter writer = new OutputStreamWriter(connection.getOutputStream());
        writer.write(encodedData);
        writer.close();

        if (connection.getResponseCode() == HttpURLConnection.HTTP_OK) 
        {
            // OK
            return true;
        } 
        else 
        {
            // Server returned HTTP error code.
            return false;
        }
    } 
    catch (MalformedURLException e) 
    {
        e.printStackTrace();
        return false;
    } 
    catch (UnsupportedEncodingException e)
    {
        e.printStackTrace();
        return false;
    }
    catch (IOException e) 
    {
        e.printStackTrace();
        return false;
    }
}
```