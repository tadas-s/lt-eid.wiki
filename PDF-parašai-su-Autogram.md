# Autogram

[Autogram][1] yra Slovensko.Digital atviro kodo projektas, prasidėjęs kaip įrankis 
dokumentų parašams su Slovėnijos eID. O šiuo metu yra galimybė naudotis ir su
praktiškai bet kokiomis PKCS11 suderinamomis kortelėmis.

# Pasiruošimas darbui su lt-eid

_Settings_ -> _Signature Validation_ pažymėkite _Lithuania_:

<img width="50%" src="https://github.com/user-attachments/assets/00d59317-823f-405e-b979-daf902010f71" />

_Settings_ -> _Other_ -> _Path to custom driver for PKCS11 token_ įveskite `/opt/lt-eid/lib/lt-eid-pkcs11.so`:

<img width="50%" src="https://github.com/user-attachments/assets/ea0a5c6f-fa76-4285-8188-8b953ce38503" />

# PDF pasirašymas

Vartotojo dokumentacija: https://docs.autogram.slovensko.digital

Pasirašymo metu pasirinkite _Custom driver for PKCS11 Token, slot 2_:

<img width="50%" src="https://github.com/user-attachments/assets/9b9e68ba-2f40-46ed-8398-1bf39ab9791d" />

[GoSign][2] ir panašios parašo tikrinimo svetainės dokumentą atpažįsta kaip pasirašytą, bet be laiko žymos:

<img width="50%" src="https://github.com/user-attachments/assets/83f7ad94-8b12-4b5f-aeb0-f182c76417b8" />

# Laiko Žymos

Autogram gali "uždėti" laiko žymas, tačiau šiuo metu nežinau ar egzistuoja bent vienas Lietuvoje 
pripažįstamas ir viešas/nemokamas laiko žymų serveris. 

RRT laiko žymų tiekėjų sąrašas: https://rrt.lt/veiklos-sritys/skaitmenine-erdve/patikimumo-uztikrinimo-paslaugos/laiko-zymos

[1]: https://github.com/slovensko-digital/autogram
[2]: https://www.gosign.lt/lt/tikrinimas
