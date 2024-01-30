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
Prijedlog je da se za izradu projektong zadatka koristimo PIC24FJG4GA002-SP mikrokontroler, a datasheet istog je dostupan na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf). Data komponenta se **ne** nalazi unutar softvera pa ju je potrebno importovati - dostupno na [linku](https://www.mouser.co.uk/ProductDetail/Microchip-Technology/PIC24FJ64GA002-I-SP?qs=V%2FyyTCAHA4ChMHX5BWhjEA%3D%3D).

Mikrokontroler se sastoji od 28 pinova, a potrebno je obratiti pažnju na minimalan skup pinova koji obavezno treba da budu povezani:
* Svi pinovi VDD i VSS (pinovi za napajanje), kao i AVDD i AVSS (ako ih mikrokontroler posjeduje)
* MCLR pin (Master Clear Pin) za resetovanje i programiranje mikrokontrolera
* ENVREG/DISVREG and Vcap/Vddcore  u zavisnosti od toga da li želimo omogućiti ili onemogućiti regulator  
  
Preporučena šema sa minimalno potrebnom konfiguracijom data je na sljedećoj slici (slika iz datasheet-a) komponente:  
![minimalna_konfiguracija](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/65df9b18-23d0-4243-b8dd-146bd5ace7ac)

Nakon što se kreira osnovna šema, potrebno je preći na dalje dopunjavanje šeme u skladu sa specifikacijama zadatka.  Prema specifikaciji može se (ali ne mora) koristiti edge connector, za spajanje sa postojećom pločom. Za sada je ideja da se koristi edge connector. Dakle potrebno je isprojektovati edge connector, te povezati ga sa mikrokontrolerom i ostatkom šeme (prije svega I2C komunikacija, te GND i napajanje). Treba naći pinove mikrok. koji služe za I2C komunikaciju (pinovi 17-SCL i 18-SDA su predefinisani).  
Nakon toga potrebno je na šemu dodati konektore za programiranje šeme. Koriste se pinovi MCLR, te pinovi PGD1 (pin 4) i PGC1 (pin 5).  
Što se tiče napajanja, za sada ideja je da se koristi postojeće napajanje sa vozila, pa je potrebno na šemi kreirati odgovarajuće konektore.  
Za komunikaciju sa aplikacijom, koju je potrebno napraviti prema specifikaciji, koristi se wifi modul. Prema tome potrebno je odabrati odgovarajući wifi modul, dodati ga na šemu i spojiti. Najvjerovatnije komunikacija ide preko UART protokola (pinovi 15-RX i 16-TX), a treba voditi razmišljati i o izboru pakovanja komponente(SMT, THT).  
Za komunikaciju sa lidarom koristi se također UART protokol, pa je potrebno pronaći preostali par pinova za UART i izvesti pinove na šemi koji će služiti za komunikaciju sa lidarom.  
Preostaje još da se zadovolje specifikacije zadatka u pogledu interfejsa prema vani, dakle treba na šemi izvući još jedan par pinova I2C komunikacije, te SPI interfejs.  

Potrebno je isplanirati dimenzije i konačan izgled pločice, ali ti podaci još uvijek nisu poznati. 