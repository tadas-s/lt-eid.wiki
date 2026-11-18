# Reikalavimai Sistemai

- Jei naudojate Firefox naršyklę - ji turi būti instaliuota kaip "deb" paketas. Įprastai Ubuntu sistemoje Firefox yra 
  instaliuojamas kaip "snap" paketas. Gidas kaip instaliuoti Firefox iš oficialios Mozilla repozitorijos - 
  https://support.mozilla.org/en-US/kb/install-firefox-linux

  Firefox instaliuotas kaip "snap" paketas "nemato" `p11-kit` posistemės reikalingos kortelės panaudojimui.

- Jei naudojate Google Chrome - turi būti instaliuota iš oficialaus Google RPM paketo (https://www.google.com/chrome/).

# Instaliacija

1. Parsisiųskite paketą iš "Releases" skilties: https://github.com/tadas-s/lt-eid/releases
   
   Paketo pavadinimas: ` lt-eid_<versija>.ubuntu<distribucija>_amd64.deb `

   Kur versija, pvz - `0.1.1`

   Distribucija - `24.04`, `26.04` ir t.t..

2. Atidarykitę ir instaliuokite paketą su savo sistemos "package manager".

3. Atsijunkite ("Log out") iš savo vartotojo paskyros ir prisijunkite atgal.

# Firefox naršyklė

Firefox naršyklėje **Settings** -> **Privacy and security** -> **Connection and software security** -> 
**Advanced Settings** -> **Managed Security Devices** spauskite "Load" pridėti naują PKCS#11 modulį 
su vardu `p11-kit` ir filename `/usr/lib/x86_64-linux-gnu/p11-kit-proxy.so`

<img width="70%" src="https://github.com/user-attachments/assets/a833c096-9418-4f95-a660-84841646a441" />

Su kortele USB skaitytuve, turėtumėt matyti kažką panašaus į:

<img width="70%" src="https://github.com/user-attachments/assets/00801b2b-4095-47a8-b211-e43d43c28dc6" />

# Google Chrome naršyklė

1. Uždarykite naršyklę.

2. Terminale įvykdykite šias komandas:
   ```
   mkdir -p ~/.pki/nssdb
   certutil -d sql:$HOME/.pki/nssdb -N --empty-password
   modutil -dbdir sql:$HOME/.pki/nssdb -add "p11-kit" -libfile /usr/lib/x86_64-linux-gnu/p11-kit-proxy.so
   ```
3. Paleiskite Google Chrome ir į adreso laukelį nukopijuokite:
   ```
   chrome://certificate-manager/clientcerts/platformclientcerts
   ```
   Jei USB skaitytuve yra ATK kortelė, turėtumėte matyti sertifikatą su savo vardu:
  
   <img width="70%" src="https://github.com/user-attachments/assets/426f24cb-ceab-4560-ad30-fba81a7c1ca7" />
