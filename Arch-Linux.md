# Instaliacija

Instaliuokite paketą:

```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/tadas-s/lt-eid-arch.git
cd lt-eid-arch
makepkg -sir
```

Įjunkite `pcscd`:

```bash
sudo systemctl enable --now pcscd.socket
```

# Atnaujimnimas

```
cd lt-eid-arch
git pull
makepkg -sir
```

# Firefox naršyklė

Firefox naršyklėje **Settings** -> **Privacy and security** -> **Connection and software security** -> 
**Advanced Settings** -> **Managed Security Devices** spauskite "Load" pridėti naują PKCS#11 modulį 
su vardu `p11-kit` ir filename `/usr/lib64/p11-kit-proxy.so`

<img width="70%" src="https://github.com/user-attachments/assets/66ed5079-dd9a-4ac6-a6c8-038155994a50" />

Su kortele USB skaitytuve, turėtumėt matyti kažką panašaus į:

<img width="70%" src="https://github.com/user-attachments/assets/22602804-cfda-4014-8429-8083e49f4fc5" />

# Chromium naršyklė

Dėmesio: veikia tik su `pacman` instaliuota naršykle.

1. Uždarykite naršyklę.

2. Terminale įvykdykite šias komandas:
   ```
   mkdir -p ~/.pki/nssdb
   certutil -d sql:$HOME/.pki/nssdb -N --empty-password
   modutil -dbdir sql:$HOME/.pki/nssdb -add "p11-kit" -libfile /usr/lib64/p11-kit-proxy.so
   ```
3. Paleiskite Google Chrome ir į adreso laukelį nukopijuokite:
   ```
   chrome://certificate-manager/clientcerts/platformclientcerts
   ```
   Jei USB skaitytuve yra ATK kortelė, turėtumėte matyti sertifikatą su savo vardu:

   <img width="70%" src="https://github.com/user-attachments/assets/430e3299-93d7-4f42-b3ec-cd3734c5017e" />

