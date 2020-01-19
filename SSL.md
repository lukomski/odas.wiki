0. Skonfigurowanie certyfikatu. Aby certfikat został przyjęty przez Flask, trzeba zmenić szyfrowanie md5 na sha256
w pliku konfiguracyjnym openssl (/etc/ssl/openssl.cnf) musiałem zmienić linijkę default_md (z wartości default) na 
```
default_md      = sha256 
```

1. Wygenerowanie certyfikatu i klucza CA:
```
openssl req -x509 -out ca.crt -keyout ca.key \
  -newkey rsa:2048 -nodes -sha256
```

2. Wygenerowanie certyfikatu i klucza dla localhost:
```
openssl req -x509 -out localhost.crt -keyout localhost.key \
  -newkey rsa:2048 -nodes -sha256 \
  -subj '/CN=localhost' -extensions EXT -config <( \
   printf "[dn]\nCN=localhost\n[req]\ndistinguished_name = dn\n[EXT]\nsubjectAltName=DNS:localhost\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth")
```
3. Stworzenie prośby o podpisanie certyfikatu
```
openssl req -new -key localhost.key -out localhost.csr
```

4. Podpisanie certyfikatu
Korzystam ze skryptu singIn (ktory jest w repo  w ssl/signIn.sh) lub na ISODzie w materiałach do przedmiotu
```
./signIn localhost.csr
```

Wygenerował się plik .pem, który jest podpisanym certyfikatem.

plik ca.key należy dodać do serwerów autoryzujących uznawanych przez przeglądarkę


Strona ma szarą kłódkę na firefoxie. Chrome ma za mocne wymagania co do bezpieczeństwa, więc tam nie działa.

Przeglądarki narzekają jeszcze w logach że jest używane SHA-1, podczas, gdy korzystam z SHA256, więc nie wiem o co chodzi.