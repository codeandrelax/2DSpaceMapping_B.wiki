Kompletan projekat sastoji se od nekoliko komponenti:  
* Štampana pločica  
   > Nakon projektovanja i izrade štampane pločice, te naručivanja potrebnih komponenata za nju (otpornici, kondenzator i sl.), potrebno je te komponente zalemiti. Sljedeći korak jeste testirati lemove, te ispitati funkcionisanje mikrokontrolera, prvo nekim jednostavnim programom kao što je uključivanje LED diode, a zatim konfigurisanje potrebnih interfejsa (UART, I2C).  
Pored mikrokontrolera na pločici imamo i drugu bitnu komponente, a to je **Wi-Fi modul**. Njega također treba posebno iskonfigurisati i testirati.  
Štampana pločica treba da je preko _edge connector_-a pričvršćena na postojeći pločicu isporučenu uz joy-it kit.

* IR Distance Click
  > Senzor mjerenja daljine, koji će nam služiti za autonomno kretanje vozila. Više informacija o senzoru, uključujući i njegov _datasheet_ može se naći na [linku](https://www.mikroe.com/ir-distance-click) .Senzor će biti pričvršćen na servo motor, koji će se okretati lijevo desno i tako pokrivati kompletan prostor oko vozila. I ova komponenta će biti posebno testirana.

* Servo motori
  > Već smo spomenuli jedan motor na koji će biti pričvršćen IR Distance Click senzor, ali imamo još dva motora za pogon točkova na vozilu. Njih je potrebno posebno iskonfigurisati i testirati rad.

* Vozilo
  > Samo vozilo kao karoserija na koju će biti pričvršćeni svi ostali djelovi.


# Lemljenje komponenata na pločicu

Nakon što smo isprojektovali pločicu, ista je poslata na izradu i naručene su potrebne komponente. Kada su pločica i komponente stigle, sljedeći korak je lemljenje.  
Prikaz pločice nakon što su komponente zalemljene

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/1ac1e87a-7742-4b56-8d4c-09d59a115c66)

# Testiranje pločice

Kada je sve zalemljeno potrebno je testirati ispravnost lemova i rada pločice.  
Prvi korak je da se provjeri da li negdje postoje kratki spojevi. To je urađeno i utvrđeno je da ne postoje nikakvi problematični lemovi, kratki spojevi i slično. Zatim spajamo napajanje na pločicu. Napajanje je ostvareno preko postojeće joy-kit pločice, koja je povezana sa našom preko edge connector-a.  iPokaže se da je sve u redu i da na odgovarajućim mjestima postoji napajanje od 3.3V kao što je i očekivano. 


![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/6383a002-69d5-4e8e-aa57-e8c5b1e54cb5)  

# Testiranje mikrokontrolera

Zatim se može preći na testiranje rada mikrokontrolera koji predstavlja jezgro naše upravljačke pločice i samog projekta.  
Ideja je da se napiše jednostavan program i pomoću alata PicKit3 spusti na mikrokontroler. Taj program će biti tzv. 'Hello World' program u oblasti embedded programiranje, a to je uključivanje i isključivanje LED diode. To ćemo uraditi tako što jedan od slobodnih pinova proglasimo za digitalni pin izlazni pin i na njega postavljamo naizmjenično logičku jedinicu i logičku nulu sa određenim periodom. Na taj pin ćemo preko breadboard-a povezati jednu LED diodu. Ovaj postupak je prikazan sljedećim GIF-om:  


![led_blink_2](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/6c5470d2-6c2c-436a-9951-a7f981aef2a1)  

# Testiranje IR Distance Click komponente

Kao što je već rečeno u uvodnom dijelu ove wiki stranice (gdje je također dat i link ka web stranici sa više informacija o samom senzoru), ova komponenta je u suštini senzor udaljenosti i služi za uočavanje prepreka, i biće postavljena na vozilo da omogući autonomno kretanje.  
U svrhu testiranja komponenta je povezana sa našom upravljačkom pločicom, tako da izlazni pin senzora bude spojen na jedan od slobodnih pinova mikrokontrolera, koji je konfigurisan kao ulazni analogni pin (izabran je pin 26, označen i kao RB14, odnosno AN9). U kodu je potrebno konfigurisati pin 26 kao ulazni analogni pin, te konfigurisati AD konvertor da prima podatke sa pina 26 i izvrši konverziju tog podatka u digitalni sa kojim možemo raditi u kodu. AD konvertor je potreban, jer IR Distance Click kao izlaz daje analogne vrijednosti napona proporcionalne udaljenosti prepreke u skladu sa podacima datim u datasheet-u.  
Kada je primljen i dekodovan podatak dobijen od senzora, u kodu je postavljen neki prag, tako da ako je vrijednost sa senzora veća od tog praga LED dioda povezana na pin 25 treba da se uključi, a ako je vrijednost ispod treba da se isključi. Napon praga je izabran tako da se dioda aktivira pri pojavljivanju prepreke na 10-ak centimetara. Kao prepreka koristi se čisti bijeli papir.

Povezivanje sa upravljačkom pločicom je kao na slici: 

![IR_Distance](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/fb5bcef6-95e9-4471-b852-7ab4d7f32da2)

A testiranje sljedećim GIF-om: 

![test](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/aa8fba3b-1522-4556-9f6d-9ecf86a8d24a)  

# Testiranje Servo motora  

Nakon sto smo provjerili ispravnost lemova, ispravnost rada mikrokontrolera i IR Distance Click senzora, potrebno je testirati servo motor na kojem će biti postavljen IR Distance Click senzor kako bi mapirao prostor. Koristi se model Jamara, servo motori koji su poznati po pouzdanosti, preciznosti i velikoj brzini odziva. Servo motor ima tri izvoda, od kojih je jedno napajanje, zatim uzemljenje i srednji izvod koji predstavlja upravljački PWM signal. Ideja je da povezemo pin RB11, odnosno pin 22 mikrokontrolera sa upravljačkim signalom servo motora i da pomoću PWM-a(Pulse Width Modulation) konrolišemo ugao za koji će se motor rotirati. Frekvencija motora iznosi 50Hz, odnosno ima period od 20ms tako da bismo motor okrenuli za 90 stepeni potrebmo je da duty cycle iznosi 7.5% odnosno 1.5ms visokog logičkog nivoa, odnosno za 180 stepeni duty cycle iznosi 10% tj. 2ms, kao što je prikazano na slici ispod.

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/ebb6804f-8ea0-46d9-95df-3468d5f20d16)  

Povezivanje sa upravljačkom pločicom dato je na slici:  

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/589195c8-d37b-42ab-89b6-5b57a8f5b230)  

Prikaz rada step motora dat je ispod.  

![boki](https://github.com/codeandrelax/2DSpaceMapping_B/assets/127748379/177d793a-133c-4d4b-afc7-5b635b6226c3)
