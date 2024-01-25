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
Za izradu projektong zadatka koristimo PIC24FJG4GA002-SP mikrokontroler, a datasheet istog je dostupan na [linku](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/39881e.pdf). Data komponenta se **ne** nalazi unutar softvera pa ju je potrebno importovati - dostupno na [linku](https://www.mouser.co.uk/ProductDetail/Microchip-Technology/PIC24FJ64GA002-I-SP?qs=V%2FyyTCAHA4ChMHX5BWhjEA%3D%3D).

Mikrokontroler se sastoji od 28 pinova, a potrebno je obratiti pažnju na minimalan skup pinova koji obavezno treba da budu povezani:
* Svi pinovi VDD i VSS (pinovi za napajanje)
* MCLR pin (Master Clear Pin)
* ENVREG/DISVREG and Vcap/Vddcore

![image](https://github.com/codeandrelax/2DSpaceMapping_B/assets/128498621/b3725774-f27d-4771-980b-12e763f774a5)

Pin 1 MCLR pruža dvije funkcije uređaja: resetovanje i programiranje i testiranje. 

I2C, UART i SPI interfejsi su nam potrebni za komunikaciju mikrokontrolera sa ostalim periferijama. Pin 17-SCL i pin 18-SDA su predefinisani pinovi za I2C. Oni su preko pullup otpornika spojeni na napajanje. Za UART interfejs koristimo pinove 15 i 16 (RX i TX). Pinove 26, 25, 24, 23 koristimo za SPI komunikaciju. 
  