Kao što je već rečeno na wiki stranici stranici Planiranje projektovanja šeme, postoji nekoliko faza projektovanja. Prva faza je izbor mikrokontrolera koji zadovoljava specifikacije i dalje projektovanje ide u zavisnosti od njega. Izabran je mikrokontroler PIC24FJG4GA002 i njegov datasheet je na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf).  

## Dodavanje mikrokontrolera i osnovne šeme  
U datasheet-u se može naći preporučena osnovna šema ukoliko se izabere dati mikrokontroler. Ona izgleda ovako:  
![minimalna_konfiguracija](https://github.com/codeandrelax/2DSpaceMapping_B/assets/74966262/2ea43cea-b871-41c4-8dc4-a841f1b7e362)

Dakle neophodno je koristiti sprežne kondenzatore između pinove VDD i VSS vrijednosti 0.1uF. Što se tiče šeme to je za sada sve što nam je bitno, ali za kasnije projektovanje biće bitno referencirati se na datasheet da bi se izabrao pravi tip kondenzatora, kao i minimalna daljina postavljanja pinova u odnosu na pinove mikrokontrolera.  
Dalje imamo dva otpornika jedan vrijednosti  i kondenzator povezani na MCLR pin. MCLR pin ima dvije funkcije, koristi se pri programiranju i pri resetovanju mikrokontrolera. Detaljnije o tome kada budemo govorili o [dodavanju bloka za programiranje na šemu](#dodavanje-bloka-za-programiranje-na-šemu).  

## Dodavanje bloka za programiranje na šemu

## Dodavanje WiFi modula na šemu

## Dodavanje bloka za napajanje na šemu

## Dodavanje bloka interfejsa za eksternu komunikaciju na šemu
   