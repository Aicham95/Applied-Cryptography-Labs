# Commandes utilisées

## Génération d'une clé aléatoire

```bash
openssl rand -hex 16
```

---

## Génération d'une clé à partir d'un mot de passe

```bash
openssl enc -aes-256-cbc -pbkdf2 -k motdepasse -P
```

---

## Chiffrement AES

```bash
openssl enc -aes-256-cbc -in message.txt -out message.aes
```

---

## Déchiffrement AES

```bash
openssl enc -aes-256-cbc -d -in message.aes -out message_dechiffre.txt
```

---

## Chiffrement DES

```bash
openssl enc -des-cbc -in message.txt -out message.des
```

---

## Déchiffrement DES

```bash
openssl enc -des-cbc -d -in message.des -out message.txt
```

---

## Chiffrement Triple DES

```bash
openssl enc -des-ede3-cbc -in message.txt -out message.3des
```

---

## Déchiffrement Triple DES

```bash
openssl enc -des-ede3-cbc -d -in message.3des -out message.txt
```