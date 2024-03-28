# Projektovanje otiska i _footprint_-a za _edge connector_

Na osnovu istraživanja dokumentacije pločice koja nam je isporučena, može se doći do dimenzija koje treba zadovoljavati edge connector koji je potrebno isprojektovati. Za projektovanje edge connectora korišten je KiCad alat. Da bi se kreirao i koristio edge connector u daljem radu, potrebno je prvo kreirati njegov simbol, koji koristimo na električnoj šemi, a zatim kreirati i njemu odgovarajući otisak (footprint) za korištenje pri kreiranju PCB-a.

Dimenzije koje smo koristili pri kreiranju šeme su sljedeće: 
![edge_connector](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/ebc022b4-6bbe-467e-8aca-0c98a85d4e87)

Dakle, razmak između pojedinih pinova edge connector-a treba da bude 1.27mm, a širana jednog pina 0.8mm, a ukupna širina pinova je 49.53mm.

Pri kreiranju edge connector-a korištena je kao referenca ploča pod nazivom BBC micro:bit koje je kompatibilna sa postojećom pločiom iz JOY-Car kit-a, u smislu rasporeda pinova.   
![BBC micro-bit2](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/8eab1d8c-58a0-45fc-b1d3-34578a65533f)

Na sljedećim slikama prikazan je simbol kao i otisak edge-connectora kojeg smo realizovali. 

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/7838662a-8802-4248-a08f-28378c26fd36)


# Projektovanje šeme

Kao što je već rečeno na wiki stranici stranici Planiranje projektovanja šeme, postoji nekoliko faza projektovanja. Prva faza je izbor mikrokontrolera koji zadovoljava specifikacije i dalje projektovanje ide u zavisnosti od njega. Izabran je mikrokontroler PIC24FJG4GA002 i njegov datasheet je na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf).  
Izgled projektovane šeme koja odgovara zahtjevima projekta, spremne za rutiranje i izradu PCB pločice dat je na slici ispod.

![viber_image_2024-01-31_13-06-55-522](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/eea813ea-de78-49f0-b9a4-45294397bd51)
 
### Dodavanje mikrokontrolera i osnovne šeme  
U datasheet-u se može naći preporučena osnovna šema ukoliko se izabere dati mikrokontroler. Ona izgleda ovako:  
![minimalna_konfiguracija](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/2ea43cea-b871-41c4-8dc4-a841f1b7e362)

-Dakle neophodno je koristiti sprežne kondenzatore između pinove VDD i VSS vrijednosti 0.1uF. Što se tiče šeme to je za sada sve što nam je bitno, ali za kasnije projektovanje biće bitno referencirati se na datasheet da bi se izabrao pravi tip kondenzatora, kao i minimalna daljina postavljanja pinova u odnosu na pinove mikrokontrolera.  
-Dalje imamo dva otpornika jedan vrijednosti 10kΩ i drugi od 100Ω do 470Ω, te kondenzator od 0.1uF povezani na MCLR pin i na odgovarajući način na napajanje i na masu. MCLR pin ima dvije funkcije, koristi se pri programiranju i pri resetovanju mikrokontrolera. Detaljnije o tome kada budemo govorili o [dodavanju bloka za programiranje na šemu](#dodavanje-bloka-za-programiranje-na-šemu).  
-Ono što je još ostalo za kao dio osnovne konfiguracije šeme jeste spajanje pinova DISVREG (u slučaju našeg mikrokontrolera), te pina VCAP/VDDCORE. Ovi pinovi služe za omogućenje odnosno onemogućenje naponskog regulatora. Ukoliko želimo da naponski regulator bude **omogućen** potrebno je DISVREG spojiti na GND, a u tom slučaju VCAP/VDDCORE se spaja preko low-ESR(<5Ω) keramičkog kondenzatora od 10uF na GND.  
Ako želimo da **onemogućimo** regulator spajamo DISVREG na VDD, a u tom slučaju je na VCAP/VDDCORE potrebno dovesti posebno napajanje sa nominalnih 2.5V. Opciono u ovom slučaju, moguće je i DISVREG i VCAP/VDDCORE spojiti na isti nominalni napon od 2.5V. Vidi datasheet (strana 215). Slika ispod:  
![VCAP-VDDCORE](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/8965e5f7-bf2b-432f-9898-3cb2cf1726ec)  

Osnovna šema data je na sljedećoj slici:  
 
![osnovna_sema](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/a6590d35-2627-429c-8d2f-82527fe69aa8)



### Dodavanje WiFi modula na šemu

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

Povezivanje wiFi modula WRL-17146 sa mikrokontrolerom prikazano je na sljedećoj slici. Prilikom povezivanja potrebno je dodati i bypass kondenzator od 100 nF. Reset i enable signal smo pomoću pull up otpornika od 10kOhm povezali na napajanje od 3.3V . Ukoliko je prekidač zatvoren reset signal se povezuje na masu, te se modul resetuje.

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/eaa860ca-3cb0-48bb-88b6-ce01e0a7a462)


### Dodavanje bloka za programiranje na šemu

Blok za programiranje podrazumijeva postavljanje odgovarajućih konektora na šemu predviđenih za programiranje mikrokontrolera. Za programiranje ćemo koristiti alat pod nazivom PICkit3. Njegov izgled je dat na sljedećoj slici: 
![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/cff2bae6-0c7e-4610-a44a-b554880a33df)  

Kao što se vidi sa slike za korištenje ovog alata neophodno je obezbijediti konektore za 5 pinova. MCLR pin je pin 1 kontrolera, a i na PICkit3 je označen sa 1. Pošto se MCLR pin može koristiti i za programiranje i za resetovanje, u slučaju kada ga koristimo za programiranje potrebno je odvojiti kondenzator C1 od ostatka šeme i za to se koristi jumper, kao što smo već vidjeli na šemi sa slike 3. Sljedeća dva pina su napajanje i masa i njih spajamo standardno na Vdd odnosno na GND. 
Nakon toga slijede pinovi 4 PGD i 5 PGC. To su pinovi koji koristeći ICSP protokol služe konkretno za samo programiranje. Ono o čemu treba voditi računa jeste da konektori za ove pinove budu što bliže odgovarajućim pinovima mikrokontrolera. U datasheet-u se još navodi da pul-ap otpornici, diode u serijskoj vezi i kondenzatori nisu prepopučeni, jer mogu da ometaju komunikaciju između mikrokontrolera i uređaja. 
Šema nakon dodavanja konektora za PICkit3 i povezivanja sa mikrokontrolerom izgleda kao na slici:  

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/8a852b6a-6cf7-4d3c-99f1-047adb5d4f40)


### Dodavanje bloka za napajanje na šemu

Blok za napajanje za sada nećemo projektovati, već ćemo koristiti napajanje od 3.3V koje možemo povezati preko već postojeće pločice iz joy-it kita. Za komunikaciju sa tom pločicom projektovali smo edge connector, pa u suštini napajanje dobijamo preko edge connector-a. Napajanje od 3.3V zadovoljava potrebe našeg mikrokontrolera, kao i wifi modula, te PICkit3 alata koji ćemo koristiti za programiranje. 

### Dodavanje edge connectora na šemu

Edge connector smo projektovali da bismo mogli komunicirati direktno sa već postojećom pločicom na vozilu. Više informacija o samom edge connetor može se naći na našoj wiki stranici Projektovanje otiska i footrprint-a za edge connector. Kao što smo rekli u poglavlju 4, napajanje ćemo uzimati sa postojeće pločice preko edge connector-a. To se može vidjeti sa sljedeće slike, gdje smo ažurirali šemu dodavanjame edge connector-a:  
![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/68edb453-d703-4722-8a6c-9624a7d85659)

Osim samog napajanja, edge connector nam je bitna za komunikaciju preko I2C protokola, kojim ćemo upravljati kretanjem vozila. Na vozilu postoje dva točka sa motorima, koji se direktno upravljaju I2C protokolom, kao što je objašnjeno na wiki stranici **Izučavanje dobijene štampane pločice**. 

### Dodavanje bloka interfejsa za eksternu komunikaciju na šemu

Dodavanje interfejsa za eksternu komunikaciju prikazano je na slici na slici ispod.  
![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/d58d266e-553f-48d2-9d48-0aa800ff4c58)  
Od interfejsa za komunikaciju spoljnim komponentama koristićemo SPI, UART i I2C komunikacione interfejse.  
**SPI**  
SPI (Serial Peripheral Interface) je serijski komunikacioni interfejs koji se često koristi za povezivanje mikrokontrolera sa perifernim uređajima, kao što su senzori, ekranu, memorijski čipovi itd. Ovaj interfejs je široko korišćen zbog svoje jednostavnosti i brzine.
SPI ima četiri linije za komunikaciju, a to su:  
1. SDI(Serial Data In) - serijska linija za primanje podataka koja je povezana na pin broj 26 mikrokontrolera.  
2. SDO(Serial Data Out) - serijska linija za slanje podataka koja je povezana na pin broj 25 mikrokontrolera.  
3. SCK(Serial Clock) - takt impuls koji je povezan na pin 24 mikrokontrolera.  
4. SS(Slave Select) - signal za selektovanje slave uredjaja (ukoliko ih ima više), koji je povezan na pin 23 mikrokontrolera.

**UART**  
UART (Universal Asynchronous Receiver/Transmitter) je komunikacioni interfejs koji omogućava serijsku asinhronu komunikaciju između uređaja. Asinhrona komunikacija znači da podaci nisu sinhronizovani pomoću zajedničkog clock signala, već se koriste start i stop biti kako bi  označili početak i kraj svakog bajta podataka.Za komunikaciju se koriste dvije fizičke linije:  
1. TX(Transmit) - linija za slanje podataka koja se sa mikrokontrolerom povezuje pomoću pina broj 22.  
2. RX(Receive) - linija za primanje podataka koja se sa mikrokontrolerom povezuje pomoću pina broj 21.

**I2C**  
I2C (Inter-Integrated Circuit) je serijski komunikacioni interfejs koji omogućava sinhronu serijsku komunikaciju između više uređaja koristeći minimalan broj žica. Koristi dvije linije za komunikaciju:  
1. SDA(Serial Data Line) - linija za prevos podataka koja je povezana na pin broj 18 mikrokontrolera.  
2. SCL(Serial Clock) - linija za prenos takta koja je povezana na pin broj 17 mikrokontrolera.  
Da bi komunikacija bila ispravna potrebno je na svaku od linija za komunikaciju dodati i pull up otpornik od 4.7kOhm.


# Odabir komponenata

Potrebne komponente ćemo odabrati iz kataloga sa sajta *MOUSER Electronics* koji se nalazi na sljedećem [linku](https://eu.mouser.com/).
 
### Mikrokontroler
Odabrani mikrokontroler je PIC24FJ64GA004 iz porodice mikrokontrolera PIC24 i nalazi se na [linku](https://eu.mouser.com/ProductDetail/Microchip-Technology/PIC24FJ64GA002-I-SP?qs=V%2FyyTCAHA4ChMHX5BWhjEA%3D%3D).

Izgled kućišta mikrokontolera dat je na slici ispod:

![pic24fj64ga002-iss-joXLlzIc-dqR0ADPkj](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/d8ebc625-22af-4cc2-9c6d-a03922becd5c)**

### Otpornik

Potrebno nam je više SMD otpornika različitih vrijednosti.
- 3 otpornika vrijednosti 10 kOhms, na [linku](https://eu.mouser.com/ProductDetail/TE-Connectivity-Holsworthy/2176093-5?qs=IXkKOuu5vnGmitm8Iek5Bw%3D%3D)
- 1 otpornik vrijednosti 470 Ohms, na [linku](https://eu.mouser.com/ProductDetail/Panasonic/ERA-6VEB4700V?qs=rI7uf1IzohTT0%252B8PKoX9XQ%3D%3D)
- 4 otpornika vrijednosti 4.7 kOhms, na [linku](https://eu.mouser.com/ProductDetail/Panasonic/ERA-6AED472V?qs=sGAEpiMZZMtlubZbdhIBINE5Vwz7C5t%2FD0UkB32ORb8%3D)

Prikaz otpornika na slici ispod

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/7c37341e-fdda-4763-8e9c-93e5d9589cb6)

### Kondenzator

Potrebno nam je više SMD kondenzatora različitih vrijednosti i materijala.

- 4 keramička kondenzatora vrijednosti 0.1 uF na [linku](https://eu.mouser.com/ProductDetail/KEMET/C1812C104KDRAC7210?qs=oaNt%252BxGPK2vkMHvWuyreJA%3D%3D)
- 1 keramički kondenzator vrijednosti 10 uF na [linku](https://eu.mouser.com/ProductDetail/KEMET/C1812C106K3RACAUTO?qs=axzvp2Rdp5%2FYj0sITvAtmA%3D%3D)

Prikaz kondenzatora na slici ispod

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/d04c72e6-b692-4c87-ba94-5f9c57297311)


### WiFi modul

Da bi uspostavili wiFi komunikaciju potrebno je na PCB pločici dodati i odgovarajući wiFi modul. Korišten je WRL-17146, koji je dostupan [linku](https://eu.mouser.com/ProductDetail/SparkFun/WRL-17146?qs=DPoM0jnrROXqYUXDsg9bzA%3D%3D)
Njegov prikaz dat je na slici ispod.

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/2d5d2ad6-affa-409d-a52a-9c67795e5996)


### Konektori 
12 konektora za spajanje dostupnih na [linku](https://eu.mouser.com/ProductDetail/Chip-Quik/HDR100IMP40M-G-V-TH?qs=Wj%2FVkw3K%252BMBASWNGaQOKpg%3D%3D)

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/7d31a245-0d61-40cf-a5f5-dc1ce8fea592)

Dzamper dostupan na [linku](https://eu.mouser.com/ProductDetail/TE-Connectivity/530153-2?qs=ZDXmSm13591aaDbZi3by6A%3D%3D) 

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/081fb588-9112-4790-8c37-324d7b859214)


# Rutiranje štampane pločice

Za rutiranje korištene su debljine linije za povezivanje od 0.254mm, te 0.5mm za napajanje. Rađeno je dvoslojno rutiranje. Minimalno rastojanje između komponenata je 0.1mm. 

* Layout  
  Prednja strana  

  
  ![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/9a9284d1-7b1d-4066-9272-9ef7b4c45552)
  

  Zadnja strana  

  
  ![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/afc95218-187c-423a-9530-849f2b4b1ddf)


* 3D model
  Prednja strana  

  
  ![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/608cf0e8-0053-4e18-adda-bb6d2d2b9325)


Zadnja strana    
  
   
   ![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/c20e1d82-4c65-422e-8731-4d2e7b7803da)




   