 # Sub system : cotrolling and storage unit
## FABRICATION PLAN

|part name|off the shelf or hand made|type of material used|fabrication process needed|            
|---------|--------------------------|---------------------|--------------------------|
|Servo motor|off the shelf|-|-|
|Nozzle|off the shelf|plastic|-|
|Arduino|off the shelf|-|-|
|Male to female wires|off the shelf|-|-|
|Male to male wires|off the shelf|-|-|
|Female to female wires|off the shelf|-|-|
|12V adapter|off the shelf|-|-|
|Normal wires|off the shelf|-|-|
|Arduino cable|off the shelf|-|-|
|hulk connector|off the shelf|-|-|
## Interaction aspect details
|Interaction|sub system|
|---------|-------|
|energy interaction|1|
|data interaction|1|
|material interaction|1|
|spatial interaction|1|

# Program

#include <Servo.h>

#define CW 6 

#define CCW 7 

#define aCW 8 

#define aCCW 9

Servo myservo; 

int pos = 0;   

void setup() { 


pinMode(CW, OUTPUT); 

pinMode(CCW, OUTPUT); 

pinMode(aCW, OUTPUT); 

pinMode(aCCW, OUTPUT); 

pinMode(2, OUTPUT);

pinMode(3, OUTPUT);

pinMode(4, OUTPUT);

pinMode(5, OUTPUT);

  myservo.attach(10); 
}

void loop() {{ 

for(int y= 0;y<4;y++){
  
 for (pos = 0; pos <= 120; pos += 1) { 
    // in steps of 1 degree

    myservo.write(pos);             

   delay(15);                       
  }
 

digitalWrite(CW,HIGH); 

digitalWrite(aCW,HIGH); 

delay(10000); 

digitalWrite(CW, LOW); 

digitalWrite(aCW, LOW); 

for (pos = 120; pos >= 0; pos -= 1) { 
    myservo.write(pos);              

    delay(15);                     
  }

 for(int i=0;i<1000;i++){
  
 digitalWrite(2, HIGH);

  digitalWrite(3, LOW);

  digitalWrite(4, LOW);

  digitalWrite(5, LOW);

  delay(2);

  digitalWrite(2, LOW);

  digitalWrite(3, LOW);

  digitalWrite(4, LOW);

  digitalWrite(5, HIGH);

  delay(2);

  digitalWrite(2, LOW);

  digitalWrite(3, LOW);

  digitalWrite(4, HIGH);

  digitalWrite(5, LOW);

  delay(2);

  digitalWrite(2, LOW);

  digitalWrite(3, HIGH);

  digitalWrite(4, LOW);

  digitalWrite(5,LOW);

  delay(2);

}}exit (0);
}

exit(0);}

# Built Subsystem

![](https://user-images.githubusercontent.com/46937478/57207176-32b07900-6fe9-11e9-8757-0c9740ce042a.jpeg)