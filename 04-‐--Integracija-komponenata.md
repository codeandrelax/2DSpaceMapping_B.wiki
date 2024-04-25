Integrisanje pojedinačnih komponenata, čiju ispravnost rada smo prethodno testirali, u objedinjen projekat koji zadovoljava tražene specifikacije.  

## Integracija servo motora i IR Click senzora  

Nakon što smo podesili servo motor da se okreće za ugao od 180 stepeni i IR Click senzor da očitava udaljenost, te dvije funkcionalnosti smo integrisali u jednu. IR Click senzor je pričvršćen na step motoru, što prikazano na sljedećoj slici.  
![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/610f8fe9-1975-487b-b3d0-fb91b1500c15)

IR Click senzor očitava udaljenost u pet tačaka dok servo motor obiđe ugao od 180 stepeni. Prvo skretanje servo motora je u desno, zatim u pet koraka ide zdesna u krajnju lijevu tačku. Očitavanje se vrši samo u ovom smijeru, a zatim se senzor resetuje i vrati u početno stanje.  Kada IR Click senzor očita prepreku koja se nalazi na udaljenosti od 20 cm, servo motor počinje da se rotira, tj. počinje mapiranje okoline kako bi se utvrdilo na kojoj sljedećoj poziciji je prepreka najudaljenija da bi u tom pravcu Joy Car počeo da se kreće. Princip rada integrisanog servo motora  i IR Click senzora prikazan je na sljedećem gifu.   

![ezgif com-animated-gif-maker (2)](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/77e653a8-2afb-46e0-92e5-93cba7b3c301)  

## Integracija očitavanja servo senzora sa pokretanjem vozila  

Nakon što smo integrisali IR Click senzor i servo motor, bilo je potrebno na sistem nadograditi i pokretanje vozila. Vozilo ide naprijed dok ne naidje na prepreku, a zatim se zaustavlja i senzor koji se nalazi na servo motoru očitava prostor oko vozila da bi pronašao putanju za potencijalno dalje kretanje. To je prikazano na sljedećem gifu.

![ezgif com-animated-gif-maker (1)](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/af413de0-e0bf-4751-af09-5017cca78b55)

