## Arduino beüzemelése
Az arduinót egy USB-A-USB-B kábel segítségével hozzákötjük a számítógéphez, majd elindítjuk az Ardunio IDE programot. 

## Alkatrészek hozzákötése
* A nedvességérzékelőn található VCC pint hozzákötjük a próbapanelen az 5V-hoz, a GND-t a GND-hoz, az AOUT pint pedig az Arduinon található A0 pinhez.

* A relén található VCC pint hozzákötjük a próbapanelen az 5V-hoz, a GND-t a GND-hoz, az IN pint pedig az Arduinon található A5 pinhez.

* A relénk másik végén 3 darab terminált találhatunk, így a szivattyú pozitív végét a COM és NC helyre kell bekötni, a negatívot pedig a próbapanelon taláható GND-hoz.

* A távolságérzékelő szenzor Vcc pinjét hozzákötjük a próbapanel 5V-hoz, a GND-t a GND-hoz, a Trig pint az Arduinon található 9-es pinhez, végül az Echo pint az Arduino 8-as pinjéhez.

* A DHT11 hőmérséklet és páratartalom szenzort belenyomjuk a próbapanelbe olyan módon, hogy a Vcc pin hozzákötődjön az 5V-hoz, a GND-t a GND-hoz. A szenzor Vcc melletti pinjét pedig kivezetjük a próbalpanelről és hozzákötjük az Arduino 2-es pinjéhez.

* A NodeMCU-n található D6 pint hozzákötjük az Arduino 5-ös pinjéhez, a D5-ös pint pedig a 6 pinhez. Majd egy microusb-USB-A kábel segítségével a számítógéphez csatlakoztatjuk

## Kód feltöltése

Miután a főoldalról letöltöttük a szükséges fájlokat, megnyitjuk a Arduino_code.ino nevű fájlt, a "Tools" fülben kiválasztjuk az Arduino Uno board-ot, kiválaztjuk a megfelelő portot, amelyiken az Arduino csatlakozik a számítógéphez és a kódot feltöltjük az Arduinora.

Ezután a "Tools" fülben a NodeMCU 1.0 (ESP-12E module)-t választjuk, ehhez is kiválasztjuk a megfelelő portot, majd a nodMCU-n található "flash" gomb megnyomása után feltöltjük a kódot. 

## Weboldal elkészítése

Létrehoztunk egy fiókot a 000webhost.com oldalon. Ha ez megtörtént, adjunk egy nevet és egy jelszót a weboldalunknak. Eután válasszuk ki az Upload your site opciót.

Létrehozzuk az adatbázisunkat az alááb: Manage website->Tools->Database Manager. Itt létrehozunk egy új adatbázist a New Database opcióra kattintva. Megadjuk a számunkra kedvező adatokat. Ezután belépunk a PhpMyAdmin oldalba és at sql fülre kattintunk. Ott elkészítjük az adatbázisunkat az alábbi kód lefuttatásával:

```
CREATE TABLE SensorData (
    id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    distance VARCHAR(10),
    moisture VARCHAR(10),
    humidity VARCHAR(10),
    temperature VARCHAR(10),
    reading_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) 
```

Navigáljunk el a weboldalunk File Manager opciójához. Itt a public_html mappában feltöljül a Githubról repo-nkról letöltött Weblap mappa tartalmát.

Ha ezt mind megcsináltuk az alábbi linket elérhetjük a weboldalunkat: https://diywateringstation.000webhostapp.com/

## Push notification küldése

Elsőnek navigáljunk el a https://www.pushbullet.com/-ra. Egy fiók létrehozása után válasszuk ki a telefonunk operációs rendszerét, majd telepítsük az alkalmazást. Ha a "Devices" oldalmenüben felbukkant a telefonunk a kattintsunk a "Settings" menüre, majd hozzunk létre egy új acces tokent-t a "Create Access Tokent" gomb segítségével és ezt az Access tokent másoljuk ki egy notepad-be, mert szükségünk lesz rá később.

Ha ezzel kész vagyunk navigáljuk el a https://www.pushingbox.com-ra és jelentkezzünk be google fiókunkkal. Ezután a "My services" fülre kattinva, hozzunk létre egy új service-t, ahol a Pushbullet opciót választjuk ki. Adjunk egy tetszőleges nevet, az "Access token" dobozba pedig másoljuk be a notepad-be kimentett Access tokent.

Ezután a "My scenarios" fülre kattintva, hozzunk létre egy új scenario-t tetszőleges névvel. Az "Add an action" gomb megnyomása után válasszuk ki az előbb létrehozott service-t és adjunk neki egy tetszőleges címet és üzenetet. A DevideID-t másoljuk ki egy notepad-be, mert erre később szükség lesz, mert erre hivatkozva fogjuk triggelelni a scenario-t az Arduino-nk segítségével.

Ha ezekkel mind kész vagyunk akkor töltsük le telefonunkra a Pushbullet nevű applikációt és jelentkezzünk be.




 