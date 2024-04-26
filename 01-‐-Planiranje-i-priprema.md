## Izučavanje štampane pločice dobijene u Joy-Kit setu

Za rad na projektu autonomnog vozila koristi se JOY-CAR modularni kit kompanije joy-it.com koji se sastoji iz niza komponenta iz kojih se sklapa vozilo. Uz komponente šasije, te elektronske komponente (servo motor za pogon, led svjetla i slično), postoji i štampana ploča koja služi za pogon svih elektronskih komponenata na vozilu, ali na nju mogu da se povežu i eksterne komponente za komunikaciju. Više o kompletnom kitu i o štampanoj ploči može se naći na  [linku](https://joycar.joy-it.net/en/garage/downloads). Izgled štampane ploče je kao na slici :  
![stampana_ploca](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/804d8956-32cb-49b4-a545-3ee212f2b7fe)  
Ploča ima odgovarajuće spojnice za napajanje označene sa BAT, koje može imati vrijednosti između 4.5V i 9V i koje vidimo na slici.  

Naš zadatak biće da realizujemo svoju upravljačku ploču koju ćemo 'utaknuti' u postojeći konektor ove štampane ploče i preko kojih će ove dvije ploče komunicirati. Dakle na upravljačkoj ploči koju mi realizujemo potrebno je na odgovarajući način izvesti odgovarajuće pinove tako da su ove dvije ploče kompatibilne. To ćemo uraditi tako što će na našoj ploči biti edge connector koji odgovara konektoru na postojećoj pločici. Taj edge connector treba isprojektovati tako da ima odgovarajuće dimenzije i odgovarajući broj pinova. Na osnovu edge connector-a upravljačke pločice BBC micro:bit koja se isporučuje kao standardni dio uz ovaj kit, i koja služi za programiranje vozila (a koju mi naravno nećemo koristiti) mi ćemo isprojektovati edge connector na našoj upravljačkoj ploči. Više informacija o BBC micro:bit može se naći na sljedećem linku [link](https://tech.microbit.org/hardware/edgeconnector/), a on izgleda kao na sljedećoj slici :
![micro_bit](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/6b828cb6-7e0e-401b-b6f8-3935ed6f16c8)  

Osnovni pinovi koji su nama od interesa su SDA i SCL pinovi I2C interfejsa. To je zato jer ćemo pomoću I2C interfejsa preko našeg mikrokontrolera upravljati PWM kontrolerom ugrađenim u joy-it štampanu ploču. Adresa PWM kontrolera za I2C komunikaciju je 0x70. PWM kontroler koristeći metodu PWM (Pulse Width Modulation) upravlja brzinom okretanjem točkova na koje su motori direktno povezani. Motori imaju svoju izvedene kablove koji se spajaju na mjesta predivđena za njih na ploči, označena sa MOT_R i MOT_L. Upravljanje motorima preko I2C obavlja se na sljedeći način:  
![i2c_motori](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/cc7937b1-c7c4-4f56-bda3-58b58d1347a6)  

Osim I2C pinova na ploči imamo i neku druge pinove koje možemo iskoristiti po potrebi, kao što su pin sa 3.3V ili pin sa 5V, te GND pin. Ostali pinovi su uglavnom za eventualne senzore koji se nalaze u kitu, a koje mi nećemo koristiti. Eventualno možemo koristiti pinove za LED svjetla (Pin0, FL, FR, RL, RR), te zvučnik (SPK).

## IR Distance Click
U sklopu projektnog zadatka koristi se [IR Distance Click](https://www.mikroe.com/ir-distance-click), kompaktni modul za mjerenje udaljenosti na osnovu infracrvene svjetlosti. Modul sadrži GP2Y0A60SZOF, Sharpovu senzorsku jedinicu za mjerenje udaljenosti. Senzor može mjeriti udaljenost objekata od 10 do 150 cm, koristeći metodu triangulacije za mjerenje udaljenosti. 

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/e4844782-b025-4691-abb9-739280da41f9)

IR Distance Click komunicira sa host MCU tako da šalje analogne vrijednosti preko OUT pina. Out pin dalje informacije mikrokontroleru o prisutnosti objekata i njegovoj udaljenosti, pri čemu je izlaz senzora udaljenosti obrnuto proporcionalan, što znači da kada udaljenost raste, izlaz se smanjuje. Napon napajanja ovog modula je 3.3V ili 5V. 

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/1c026e78-45f8-4042-b465-922596672227)

Na prethodnoj slici prikazan je grafik zavisnosti izlaznog napona od distance. Napon napajanja koji mi koristimo jeste 3.3V te na osnovu krive vidimo da za izlazni napon od 1.5V odgovara distanca od 15ak cm. 




## Planiranje projekovanja šeme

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

## Spisak pitanja za Project Owner-a (profesora)

* Sta je sve potrebno da obavlja autic?
* Koji tip komponenata treba da koristimo (smd ili through-hole)?
* Koji tip mikrokontrolera? 
* Koji WiFi modul?
* Koji lidar koristimo?
* Koliko slojeva treba da ima ploca?
* Ogranicenja izrade ploce :
   - minimalan razmak izmedju komponenti
   - minimalna sirina linija
   - minimalna udaljenost izmedju linija
   - minimalna udaljenost od ivica ploce 
   - razmak izmedju poligona i komponenti
* Da li treba da realizujemo kolo za napajanje?
* Da li realizujemo edge konektor? 
* Da li postoji ograničenje cijene?
    