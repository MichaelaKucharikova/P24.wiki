# P24 - Zapojenie svetelného senzora

## Základné údaje o autorovi: 
Vypracovala: 	Mgr. Michaela Kucháriková
Rok: 		2024/2025
Predmet: 	Internet veci
Ročník: 	2. RŠI

## Cieľ projektu: 	
Cieľom projektu je vytvoriť svetelný senzor. Senzor bude využívať 
mikrokotrolér ESP32, LDR svetelný senzor a rezistor. Senzor bude zaznamenávať intenzitu svetla.

## Použitie v praxi: 	
Projekt môže byť využitý v ekológií, pri zisťovaní intenzity svetelného 
smogu.
Taktiež v školách , pri vyhodnocovaní dostatočného osvetlenia tried.

## Použité komponenty:
1.	Mikrokontrolér ESP32 WROOM-32: najdôležitejšia súčiastka projektu, ktorý spracováva údaje so senzora a prostredníctvom WIFI komunikuje s Adafruit
![20250118_060525](https://github.com/user-attachments/assets/97672ec6-35fe-4873-991b-2ac34446f87f)

2.	Umiestnenie pinov na ESP32 -WROOM32 je nasledovné so sériovým číslom YYH-240827ESP32
![Snímka obrazovky 2025-01-18 061948](https://github.com/user-attachments/assets/d51b3f09-b5ad-43df-bc11-cee4ea2c80d4)

3.	Svetelný senzor GL5516 (LDR)
![Snímka obrazovky 2025-01-18 064026](https://github.com/user-attachments/assets/f7c331b3-5b2e-4f92-8d7a-ce67e7184b61)

4.	Rezistor (GND)
![Snímka obrazovky 2025-01-18 063930](https://github.com/user-attachments/assets/496b7876-172a-4263-a2df-31353e4a9c47)

5.	Doska- kontaktné pole na 400 pinov
![Snímka obrazovky 2025-01-18 063709](https://github.com/user-attachments/assets/538f04d3-b2e8-429c-b73d-c931636eddee)

6.	3 vodiče rôznej farby na zapájanie do dosky
![Snímka obrazovky 2025-01-18 064328](https://github.com/user-attachments/assets/d22a0e52-690a-4615-8241-b4d705791fe9)


## Zapojenie komponentov:	
1.	krok – zapojenie mikrokotrolér do dosky na riadok 1 stĺpec a
2.	krok – zapojenie svetelného senzoru GL5516 (LDR) do riadku 27
3.	krok - zapojenie rezistoru do riadku 27
4.	krok - prostredníctvom žlného vodiča prepojíme rezistor s mikrokontrolérom na pin GND (ideálne na pin, ktorý sa nachádza na ľavej strane a na 6 spine) s riadkom 26
5.	krok - čiernym vodičom prepojíme senzor svetla s mikrokontrolérom a to tak, že v riadku 19 s pinom na napájanie zdroja 3,3V s riadkom 27
6.	krok- aby nedošlo k preexponovaniu mikrokontroléra urobíme sľučku. Medzi rezistorom v tom istom riadku 27 zapojíme červený vodič s pinom na riadku 14, čo predstavuje pin G35
7.	krok - na prepojenie s PC je potrebné zvoliť vhodný USB kábel, na prenos dát. Inak mikrokontrolér nebude rozpoznaný.

 
![Snímka obrazovky 2025-01-18 071715](https://github.com/user-attachments/assets/3f3221d4-46ab-440e-b33e-4d20070075cb)
![Snímka obrazovky 2025-01-18 071757](https://github.com/user-attachments/assets/deb714ff-331a-46b1-a7e1-aee60c04c0d7)

 


	
## Postup práce:
1.	Inštalácia vývojového prostredia: Stiahnite a nainštalujte Arduino IDE z [arduino.cc](https://www.arduino.cc/).
2.	Inštalácia drivera pre ESP32: Postupujte podľa návodu na [Instructables](https://www.instructables.com/Get-Started-With-ESP8266-NodeMCU-Lolin-V3/).
3.	Pripojenie ESP32: Použite Micro USB kábel na pripojenie ESP32 k počítaču.
4.	Testovanie drivera: Nahrajte jednoduchý program pre výstup do sériového monitora na overenie správneho fungovania drivera. (blikanie integrovanej diódy na ESP32)
5.	Inštalácia manažéru dosky: Arduino AVR Boards, Arduino ESP32 od Espressif, esp8266, 
6.	Inštalácia knižníc: ArduinoMqttClient, WiFi101, Adafruit Fona Library, Adafruit MQTT Library, Adafruit SleepyDog Library

## Kód pre Arduino IDE:

`#include <ArduinoMqttClient.h>

#include <Adafruit_MQTT.h>
#include <Adafruit_MQTT_Client.h>
#include <Adafruit_MQTT_FONA.h>

#include <Adafruit_MQTT.h>
#include <Adafruit_MQTT_Client.h>
#include <WiFi.h>

#define LIGHT_SENSOR_PIN 35

#define WLAN_SSID       "Galaxy A51 EC6C"
#define WLAN_PASS       "tgdd1597"
#define AIO_SERVER      "io.adafruit.com"
#define AIO_SERVERPORT  1883
#define AIO_USERNAME  "MichKuchESP32"
#define AIO_KEY       "aio_WWAbRKU!muF96eV"

WiFiClient client;
Adafruit_MQTT_Client mqtt(&client, AIO_SERVER, AIO_SERVERPORT, AIO_USERNAME, AIO_KEY); //ku pripojeniu pouzivaj udaje definovane hore
Adafruit_MQTT_Publish lightFeed = Adafruit_MQTT_Publish(&mqtt, AIO_USERNAME "/feeds/light-level");

void setup() {
  Serial.begin(9600);
  WiFi.begin(WLAN_SSID, WLAN_PASS); //pripoj sa wifi
  while (WiFi.status() != WL_CONNECTED) { //kym nie si pripojeny na wifi, skus s apripajat znova
    delay(500);
    Serial.print(".");
  }
  Serial.println("WiFi pripojené."); //ked si pripojeny (while cyklus hore sa skoncil), pokracuj dalej v kode
}

void loop() {
  if (mqtt.connected()) {
    int analogValue = analogRead(LIGHT_SENSOR_PIN); //precitaj senzor
    Serial.print("Hodnota senzora = ");
    Serial.println(analogValue);   // precitana hodnota zo senzora, toto je len pomocny vypis pre mna

    if (! lightFeed.publish((long)analogValue)) {
      Serial.println(F("Nepodarilo sa odoslať na Adafruit."));
    } else {
      Serial.println(F("Odoslané na Adafruit!"));
    }
  } else {
    connect();
  }

  delay(5000);  // kazdych 5 sekund odoslat
}

void connect() {
  while (mqtt.connect() != 0) {
    Serial.println("Skúšam sa pripájať na Adafruit...");
    delay(5000);
  }
  Serial.println("Pripojené na Adafruit!");
}
`


## Zdroje: 
https://www.hwkitchen.cz/ 
https://randomnerdtutorials.com/esp32-pinout-reference-gpios/ 
https://community.platformio.org/t/getting-null-as-output-no-matter-using-serial-communication/44817/10 
https://www.youtube.com/watch?v=A3qcN2mzv0Q 