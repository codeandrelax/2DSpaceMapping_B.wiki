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
Prvi korak je da se provjeri da li negdje postoje kratki spojevi. To je urađeno i utvrđeno je da ne postoje nikakvi problematični lemovi, kratki spojevi i slično. Zatim spajamo napajanje na pločicu. Napajanje je ostvareno preko postojeće joy-kit pločice, koja je povezana sa našom preko edge connector-a. Pokaže se da je sve u redu i da na odgovarajućim mjestima postoji napajanje od 3.3V kao što je i očekivano. 


![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/6383a002-69d5-4e8e-aa57-e8c5b1e54cb5)  

Zatim se može preći na testiranje rada mikrokontrolera koji predstavlja jezgro naše upravljačke pločice i samog projekta.  
Ideja je da se napiše jednostavan program i pomoću alata PicKit3 spusti na mikrokontroler. Taj program će biti tzv. 'Hello World' program u oblasti embedded programiranje, a to je uključivanje i isključivanje LED diode. To ćemo uraditi tako što jedan od slobodnih pinova proglasimo za digitalni pin izlazni pin i na njega postavljamo naizmjenično logičku jedinicu i logičku nulu sa određenim periodom. Na taj pin ćemo preko breadboard-a povezati jednu LED diodu. Ovaj postupak je prikazan sljedećim GIF-om:  


![led_blink_2](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/6c5470d2-6c2c-436a-9951-a7f981aef2a1)  

# Testiranje IR Distance Click komponente


