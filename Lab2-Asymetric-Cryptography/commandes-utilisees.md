# Commandes utilisées

## Génération d'une clé privée RSA

```bash
openssl genrsa -out private.pem 2048
```

---

## Extraction de la clé publique

```bash
openssl rsa -in private.pem -pubout -out public.pem
```

---

## Chiffrement RSA

```bash
openssl rsautl -encrypt -pubin -inkey public.pem -in message.txt -out message.enc
```

---

## Déchiffrement RSA

```bash
openssl rsautl -decrypt -inkey private.pem -in message.enc -out message.txt
```

---

## Génération d'une clé ECC

```bash
openssl ecparam -genkey -name prime256v1 -out ecc_private.pem
```

---

## Extraction de la clé publique ECC

```bash
openssl ec -in ecc_private.pem -pubout -out ecc_public.pem
```

---

## Signature numérique

```bash
openssl dgst -sha256 -sign ecc_private.pem -out signature.bin message.txt
```

---

## Vérification de la signature

```bash
openssl dgst -sha256 -verify ecc_public.pem -signature signature.bin message.txt
```