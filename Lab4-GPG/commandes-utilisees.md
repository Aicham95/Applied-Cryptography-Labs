# Commandes utilisées

## Génération d'une paire de clés

```bash
gpg --full-generate-key
```

---

## Liste des clés

```bash
gpg --list-keys
```

---

## Export de la clé publique

```bash
gpg --export -a utilisateur > public.asc
```

---

## Import d'une clé publique

```bash
gpg --import public.asc
```

---

## Chiffrement d'un message

```bash
gpg -e -r utilisateur message.txt
```

---

## Déchiffrement

```bash
gpg -d message.txt.gpg
```

---

## Signature d'un message

```bash
gpg --sign message.txt
```

---

## Vérification d'une signature

```bash
gpg --verify message.txt.gpg
```