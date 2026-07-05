# Commandes utilisées

## Calcul d'un digest SHA256

```bash
openssl dgst -sha256 fichier.txt
```

---

## Calcul d'un digest SHA512

```bash
openssl dgst -sha512 fichier.txt
```

---

## Signature numérique

```bash
openssl dgst -sha256 -sign private.pem -out signature.bin fichier.txt
```

---

## Vérification de la signature

```bash
openssl dgst -sha256 -verify public.pem -signature signature.bin fichier.txt
```

---

## Génération d'un HMAC

```bash
openssl dgst -sha256 -hmac "secret" fichier.txt
```

---

## Vérification de l'intégrité

```bash
sha256sum fichier.txt
```