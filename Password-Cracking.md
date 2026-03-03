# Grabbing Password Hashes

on linux you can find the password hases in 
```
/etc/shadow
```
This file can only be accessed by a root privileged accounts

### to view this file you can run the commands
```
sudo tail -n 3 /etc/shadow
```

### its important to extract accounts that have hashes:
- !
- *
- !!
these signs means its a locked or no login shell acount so to extract only real acounts you can run the command
```
awk -F: '$2 ~ /^\$/' /etc/shadow
```
and you if want to extract user name + hashes you can run:

```
awk -F: '$2 ~ /^\$/ {print $1 ":" $2}' /etc/shadow
```
## format of the shadow file 
```
username:$id$|optinal|$salt$hash:...
```
and example of this is:
```
peregrin.took:$6$qIWlkSUTixsoFc/H$kKz7zMyQm6CAtVi9HN0/a5rYY7YtdQsQPR2UUMsm63BmitXGa1f4UaH3tQBLDeQzbmRcWnEW9S59/n5W8FT9z0:19229:0:99999:7:::
```
Code	Algorithm
$1$	MD5 crypt
$5$	SHA256 crypt
$6$	SHA512 crypt
$y$	yescrypt (newer systems)
