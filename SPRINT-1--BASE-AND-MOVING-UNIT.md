### BUILDING PHASE
 
# Sub system : Moving unit
## FABRICATION PLAN

|part name|off the shelf or hand made|type of material used|fabrication process needed|
|---------|--------------------------|---------------------|--------------------------|
|cycle rim|off the shelf|-|-|
|wheels|off the shelf|-|-|
|DC motors|off the shelf|-|-|
|statinory base to hold wheel|hand made|Acrylic sheet|Lase cutting|
|steel rod|off the shelf|steel|-|
|clamps|off the shelf|aluminium|-|
|pulley and belt|off the shelf|aluminium|-|
|stepper motor|off the shelf|-|-|
|nut and bolt|off the shelf|aluminium|-|

## Interaction aspect details
|Interaction|sub system|
|---------|----|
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

   for (pos = 0; pos <= 120; pos += 1) {
 
    myservo.write(pos);
              
   delay(15);                       
  }
 
digitalWrite(CW,HIGH);

digitalWrite(aCW,HIGH);
 
delay(10000); 

digitalWrite(CW, LOW);
 
digitalWrite(aCW, LOW);
 { 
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

}exit (0);

}

exit(0);}

# Built Subsystem
![](https://user-images.githubusercontent.com/46937478/57206523-fe868980-6fe3-11e9-809a-42908b3030cc.jpg)
