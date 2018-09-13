**Introdução**


Este Documento tem por objetivo demonstrar os códigos que serão utilizados na Elaboração 
do projeto "Dados Da Pinga". Através da Documentação para código Arduíno.


**Código**

#include <WiFi.h> //lib para configuração do Wifi
#include <ArduinoOTA.h> //lib do ArduinoOTA 
#include <ESPmDNS.h> //lib necessária para comunicação network
#include <WiFiUdp.h> //lib necessária para comunicação network
 
#define ledVerde 23 //este led sinaliza que o ESP foi conectado
//#define ledVermelho 22 //este led é usado como exemplo de atualização
 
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
 
  //define wifi como station (estação)
  WiFi.mode(WIFI_STA);
 
  //inicializa wifi
  WiFi.begin(ssid, password);






