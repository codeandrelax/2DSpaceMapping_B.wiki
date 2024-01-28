Da bismo ispunili zahtjeve za realizaciju projektnog zadatka potrebni su nam moduli sljedeći moduli: 
* mikrokontroler
* konektori za programiranje 
* konektor za napajanje
* WiFi modul 
* pin header za Lidar 
* I2C konektori za upravljačku ploču 
* konektori za I2C
* konektori za SPI

Na sljedećoj slici je prikazan blok dijagram komponenata 

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/0c38cf39-4298-42f9-9213-d01340fa147b)

Štampanu ploču ćemo realizovati u softverskom alatu **KiCad 7.0** dostupnom na [linku](https://www.kicad.org/download/).  
Prije samog projektovanja štampane ploče potrebno je također i KiCad-u nacrtati šemu sa svim potrebnim komponentama, vezama i konektorima.  
Prijeglo je da se za izradu projektong zadatka koristimo PIC24FJG4GA002-SP mikrokontroler, a datasheet istog je dostupan na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf). Data komponenta se **ne** nalazi unutar softvera pa ju je potrebno importovati - dostupno na [linku](https://www.mouser.co.uk/ProductDetail/Microchip-Technology/PIC24FJ64GA002-I-SP?qs=V%2FyyTCAHA4ChMHX5BWhjEA%3D%3D).

Mikrokontroler se sastoji od 28 pinova, a potrebno je obratiti pažnju na minimalan skup pinova koji obavezno treba da budu povezani:
* Svi pinovi VDD i VSS (pinovi za napajanje), kao i AVDD i AVSS (ako ih mikrokontroler posjeduje)
* MCLR pin (Master Clear Pin) za resetovanje i programiranje mikrokontrolera
* ENVREG/DISVREG and Vcap/Vddcore  u zavisnosti od toga da li želimo omogućiti ili onemogućiti regulator  
  
Preporučena šema sa minimalno potrebnom konfiguracijom data je na sljedećoj slici (slika iz datasheet-a) komponente:  
![minimalna_konfiguracija](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/65df9b18-23d0-4243-b8dd-146bd5ace7ac)


Pin 1 MCLR pruža dvije funkcije uređaja: resetovanje i programiranje i testiranje. 

I2C, UART i SPI interfejsi su nam potrebni za komunikaciju mikrokontrolera sa ostalim periferijama. Pin 17-SCL i pin 18-SDA su predefinisani pinovi za I2C. Oni su preko pullup otpornika spojeni na napajanje. Za UART interfejs koristimo pinove 15 i 16 (RX i TX). Pinove 26, 25, 24, 23 koristimo za SPI komunikaciju. 
  