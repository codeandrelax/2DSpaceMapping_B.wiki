Kao što je već rečeno na wiki stranici stranici Planiranje projektovanja šeme, postoji nekoliko faza projektovanja. Prva faza je izbor mikrokontrolera koji zadovoljava specifikacije i dalje projektovanje ide u zavisnosti od njega. Izabran je mikrokontroler PIC24FJG4GA002 i njegov datasheet je na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf).  

## Dodavanje mikrokontrolera i osnovne šeme  
U datasheet-u se može naći preporučena osnovna šema ukoliko se izabere dati mikrokontroler. Ona izgleda ovako:  
![minimalna_konfiguracija](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/2ea43cea-b871-41c4-8dc4-a841f1b7e362)

-Dakle neophodno je koristiti sprežne kondenzatore između pinove VDD i VSS vrijednosti 0.1uF. Što se tiče šeme to je za sada sve što nam je bitno, ali za kasnije projektovanje biće bitno referencirati se na datasheet da bi se izabrao pravi tip kondenzatora, kao i minimalna daljina postavljanja pinova u odnosu na pinove mikrokontrolera.  
-Dalje imamo dva otpornika jedan vrijednosti 10kΩ i drugi od 100Ω do 470Ω, te kondenzator od 0.1uF povezani na MCLR pin i na odgovarajući način na napajanje i na masu. MCLR pin ima dvije funkcije, koristi se pri programiranju i pri resetovanju mikrokontrolera. Detaljnije o tome kada budemo govorili o [dodavanju bloka za programiranje na šemu](#dodavanje-bloka-za-programiranje-na-šemu).  
-Ono što je još ostalo za kao dio osnovne konfiguracije šeme jeste spajanje pinova DISVREG (u slučaju našeg mikrokontrolera), te pina VCAP/VDDCORE. Ovi pinovi služe za omogućenje odnosno onemogućenje naponskog regulatora. Ukoliko želimo da naponski regulator bude **omogućen** potrebno je DISVREG spojiti na GND, a u tom slučaju VCAP/VDDCORE se spaja preko low-ESR(<5Ω) keramičkog kondenzatora od 10uF na GND.  
Ako želimo da **onemogućimo** regulator spajamo DISVREG na VDD, a u tom slučaju je na VCAP/VDDCORE potrebno dovesti posebno napajanje sa nominalnih 2.5V. Opciono u ovom slučaju, moguće je i DISVREG i VCAP/VDDCORE spojiti na isti nominalni napon od 2.5V. Vidi datasheet (strana 215). Slika ispod:  
![VCAP-VDDCORE](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/8965e5f7-bf2b-432f-9898-3cb2cf1726ec)  

Osnovna šema data je na sljedećoj slici:  
 
![osnovna_sema](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/a6590d35-2627-429c-8d2f-82527fe69aa8)



## Dodavanje bloka za programiranje na šemu

## Dodavanje WiFi modula na šemu

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/3edde614-ac8e-450b-8109-f3fca4b33dda)

Za uspostavljanje wiFi komunikacije potrebno je koristiti wiFi modul WRL-17146, prikazan na slici iznad. Osnovna komponenta ovog modula je mikrokontroler ESP8266.
Neke od osnovnih osobina ovog modula su:
- L106 32-bitni mikrokontroler sa radnim taktom od 80 MHz.
- Ugradjena radna memorija, 64 KB instrukcijskog RAM-a i 96 KB RAM-a za podatke, te je podržano i do 4 MB eksterne fleš memorije.
- Podržava 802.11 b/g/n standarde bežične komunikacije
- Radna voltaža modula je obično izmedju 3.3V i 3.6V, što ga čini kompatibilnim sa većinom mikrokontrolera.
- Podržava I2C, SPI, UART, PWM i druge komunikacijske protokole.
- Niz GPIO pinova koji omogućavaju povezivanje sa drugim senzorima, aktuatorima itd. 
- Optimizovan za nisku potrošnju energije, čime se olakšava rad sa baterijama i uredjajima sa ograničenim izvorima energije.

**Pinovi za povezivanje WRL-17146**

Prilikom povezivanja ovog modula potrebno je na odgovarajući način spojiti 6 pinova, prikazanih na slici ispod.

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/134a79f5-750c-44e2-92ba-6f8489039709)

  1.GND - pin za uzemljenje  
  2.TXO - linija za slanje podataka pomoću UART-a  
  3.GPIO2 - pin opšte namjene, broj 2  
  4.CHPD - linija za omogućenje/onemogućenje modula  
  5.GPIO1 - pin opšte namjene, broj 1  
  6.RST - linija za resetovanje modula  
  7.RX0 - linija za primanje podataka pomoću UART-a  
  8.VCC - linija za napanje, obično od 3.3V  

**Povezivanje modula WRL-17146 sa mikrokontrolerom**

Povezivanje wiFi modula WRL-17146 sa mikrokontrolerom prikazano je na sljedećoj slici.

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/0138a644-7543-46e8-8f2d-ff2a22295394)



## Dodavanje bloka za napajanje na šemu

## Dodavanje bloka interfejsa za eksternu komunikaciju na šemu

## Dodavanje edge connectora na šemu
   