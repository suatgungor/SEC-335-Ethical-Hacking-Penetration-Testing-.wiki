# Grabbing Password Hashes

On Linux you can find the password hashes in:

```
/etc/shadow
```

This file can only be accessed by root privileged accounts.

## Viewing the File

```bash
sudo tail -n 3 /etc/shadow
```

## Extracting Real Accounts

It's important to extract accounts that have hashes. The following signs mean it's a locked or no login shell account:

- `!`
- `*`
- `!!`

To extract only real accounts:

```bash
awk -F: '$2 ~ /^\$/' /etc/shadow
```

To extract username + hashes only:

```bash
awk -F: '$2 ~ /^\$/ {print $1 ":" $2}' /etc/shadow
```

## Shadow File Format

```
username:$id$|optional|$salt$hash:...
```

**Example:**

```
peregrin.took:$6$qIWlkSUTixsoFc/H$kKz7zMyQm6CAtVi9HN0/a5rYY7YtdQsQPR2UUMsm63BmitXGa1f4UaH3tQBLDeQzbmRcWnEW9S59/n5W8FT9z0:19229:0:99999:7:::
```

### Hash Algorithm Codes

| Code | Algorithm |
|------|-----------|
| `$1$` | MD5 crypt |
| `$5$` | SHA256 crypt |
| `$6$` | SHA512 crypt |
| `$y$` | yescrypt (newer systems) |

---

## Using Unshadow

Combine `/etc/passwd` and `/etc/shadow` into one file:

```bash
unshadow etc_passwd.txt etc_shadow.txt > unshadow.txt
```

The resulting format looks like:

```
username:hash:UID:GID:home:shell
```

---

## Cracking with John the Ripper

```bash
john --wordlist=listofwords.txt unshadow.txt
```

To view cracked passwords:

```bash
john --show unshadow.txt
```

> **Note:** John can automatically detect `$6$` as SHA512.

---

## Cracking with Hashcat

> **Note:** Hashcat needs the hash string only, not the whole shadow line.

---

## Password Reflections

This lab felt more realistic working with the hashes and using John and Hashcat. It did help me understand how Linux stores its passwords and how salting works. My biggest challenge with this lab was how long it took to crack them, which is what made it realistic, but I feel like the same experience could've been shown with a smaller wordlist because the whole process took me around 2 hours.
