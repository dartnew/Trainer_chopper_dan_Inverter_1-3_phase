# Trainer_chopper_dan_Inverter_1-3_phase
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27,16,2);
#define CHOPPER_MODE 2
#define INVERTER_MODE 4
#define POT A0
#define CHOPPER_PWM 3
#define RH 5
#define RL 7
#define SH 8
#define SL 9
#define TH 10
#define TL 11
#define RELAY 12

void setup()
{
pinMode(CHOPPER_MODE,INPUT_PULLUP);
pinMode(INVERTER_MODE,INPUT_PULLUP);

pinMode(CHOPPER_PWM,OUTPUT);
pinMode(RH,OUTPUT);
pinMode(RL,OUTPUT);
pinMode(SH,OUTPUT);
pinMode(SL,OUTPUT);
pinMode(TH,OUTPUT);
pinMode(TL,OUTPUT);
pinMode(RELAY,OUTPUT);

lcd.init();
lcd.backlight();

String anggota[] = {"Yoda", "Arsyam", "Fathan", "Athaya", "Nopal"};

for(int i = 0; i < 5; i++) {
lcd.clear();
lcd.setCursor(0,0);
lcd.print("KELOMPOK:");     

lcd.setCursor(0,1);
lcd.print(anggota[i]);      
delay(3000);                
}

lcd.clear();
lcd.setCursor(0,0);
lcd.print("CHOPPER-INV");
lcd.setCursor(0,1);
lcd.print("TRAINER");

delay(2000);
lcd.clear();
}

void loop()
{
bool chopper = digitalRead(CHOPPER_MODE)==LOW;

bool inverter = digitalRead(INVERTER_MODE)==LOW;

int adc = analogRead(POT);

int duty = map(adc,0,1023,0,255);

int persen = map(adc,0,1023,0,100);


if(chopper && !inverter)
{
digitalWrite(RELAY,LOW);

inverterOff();

analogWrite(CHOPPER_PWM,duty);

lcd.setCursor(0,0);
lcd.print("MODE:CHOPPER ");

lcd.setCursor(0,1);
lcd.print("DUTY:");
lcd.print(persen);
lcd.print("%    ");
}


else if(inverter && !chopper)
{
analogWrite(CHOPPER_PWM,0);

digitalWrite(RELAY,HIGH);

lcd.setCursor(0,0);
lcd.print("MODE:INVERTER");

lcd.setCursor(0,1);
lcd.print("3PHASE 50Hz  ");

inverter3Phase();
}


else
{
analogWrite(CHOPPER_PWM,0);

inverterOff();

digitalWrite(RELAY,LOW);

lcd.setCursor(0,0);
lcd.print("MODE : OFF   ");

lcd.setCursor(0,1);
lcd.print("SYSTEM STOP  ");
}
}


void inverterOff()
{
digitalWrite(RH,LOW);
digitalWrite(RL,LOW);

digitalWrite(SH,LOW);
digitalWrite(SL,LOW);

digitalWrite(TH,LOW);
digitalWrite(TL,LOW);
}


void inverter3Phase()
{
int t = 3;

digitalWrite(RH,HIGH);
digitalWrite(RL,LOW);

digitalWrite(SH,LOW);
digitalWrite(SL,HIGH);

digitalWrite(TH,LOW);
digitalWrite(TL,HIGH);

delay(t);

digitalWrite(RH,HIGH);
digitalWrite(RL,LOW);

digitalWrite(SH,HIGH);
digitalWrite(SL,LOW);

digitalWrite(TH,LOW);
digitalWrite(TL,HIGH);

delay(t);

digitalWrite(RH,LOW);
digitalWrite(RL,HIGH);

digitalWrite(SH,HIGH);
digitalWrite(SL,LOW);

digitalWrite(TH,LOW);
digitalWrite(TL,HIGH);

delay(t);

digitalWrite(RH,LOW);
digitalWrite(RL,HIGH);

digitalWrite(SH,HIGH);
digitalWrite(SL,LOW);

digitalWrite(TH,HIGH);
digitalWrite(TL,LOW);

delay(t);

digitalWrite(RH,LOW);
digitalWrite(RL,HIGH);

digitalWrite(SH,LOW);
digitalWrite(SL,HIGH);

digitalWrite(TH,HIGH);
digitalWrite(TL,LOW);

delay(t);

digitalWrite(RH,HIGH);
digitalWrite(RL,LOW);

digitalWrite(SH,LOW);
digitalWrite(SL,HIGH);

digitalWrite(TH,HIGH);
digitalWrite(TL,LOW);

delay(t);
}
