# Reikalavimai Sistemai

- Jei naudojate Firefox naršyklę - ji turi būti instaliuota iš oficialaus Fedora RPM paketo:
  
  <img width="50%" src="https://github.com/user-attachments/assets/7cdcfbb3-34d0-486d-96b1-8bb6bc50e194" />

  Firefox instaliuotas kaip "flatpack" paketas "nemato" `p11-kit` posistemės reikalingos kortelės panaudojimui.

- Jei naudojate Google Chrome - turi būti instaliuota iš oficialaus Google RPM paketo (https://www.google.com/chrome/).

# Instaliacija

1. Parsisiųskite paketą iš "Releases" skilties: https://github.com/tadas-s/lt-eid/releases
   
   Paketo pavadinimas: `lt-eid-<versija>.<distribucija>.x86_64.rpm`

   Kur versija, pvz - `0.1.0-15`

   Distribucija - `fc44` - Fedora 44, `fc45` - Fedora 45, ir t.t..

2. Atidarykitę ir instaliuokite paketą su savo sistemos "package manager".

3. Atsijunkite ("Log out") iš savo vartotojo paskyros ir prisijunkite atgal.

# Darbo su nauja ATK pradžia

1. Įsidėmėkite kortelės prieigos kodą ("CAN" arba "card access number"). Prieigos kodas yra 6 skaitmenys kortelės averso dešniajame apatiniame kampe:
   
   <img width="33%" src="https://github.com/user-attachments/assets/f97857e9-4198-47fe-84b5-649ff802e9fc" />

2. Įdėjus kortelę į skaitytuvą pasirodys kortelės prieigos kodo įvedimo langelis:

   <img width="33%" src="https://github.com/user-attachments/assets/4ed19b50-2ed8-46b1-8ed0-1066fd62e1ef" />

3. Įveskite kortelės prieigos kodą, spauskite "Continue". Teisingai įvestas kodas bus išsaugotas ir panaudotas kitų sesijų metu.

