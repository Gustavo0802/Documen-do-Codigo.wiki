**Introdução**


Este Documento tem por objetivo demonstrar os códigos que serão utilizados na Elaboração 
do projeto "Dados Da Pinga". Através da Documentação para código Arduíno.


**Código**

#include <ESP8266WiFi.h> //lib do wifi para o ESP8266
#include <ESP8266WiFiMulti.h> //lib do wifi para o ESP8266
#include <ArduinoOTA.h> //lib do ArduinoOTA
 
#define ledVerde 23 //este led sinaliza que o ESP foi conectado
//#define ledVermelho 22 //este led é usado como exemplo de atualização
 
ESP8266WiFiMulti wifiMulti;
 
const char* ssid = "robotica"; //nome da rede
const char* password = "12345678"; //senha da rede
 
void setup()
{
   //define pino como saída
   pinMode(ledVerde,OUTPUT);
    
   //define pino como saída
   //código da atualização 
   //pinMode(ledVermelho,OUTPUT);
    
   //inicia serial com 115200 bits por segundo
   Serial.begin(115200);
    
   Serial.println("Booting");   
    
   wifiMulti.addAP(ssid, password); 
    
   Serial.println("Connecting ...");
    
   while (wifiMulti.run() != WL_CONNECTED)
   {       
       delay(250);
       Serial.print('.'); <br />
   }
