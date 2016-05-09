    #include <Stepper.h>

    #define soundPin0 31
    #define soundPin1 33
    #define soundPin2 35
    #define soundPin3 37
    #define soundPin4 39
    #define soundPin5 41
    #define soundPin6 43
    #define soundPin7 45
    #define soundPin8 47
    #define soundPin9 49

    int inPin1 = 22;
    int inPin2 = 24;
    int inPin3 = 26;
    int inPin4 = 28;

    int steps = 1019; //4076 per revolution  //2038 steps creates one half full revolution //1 step = 0.176 degrees
    int button1_pin = 3;
    int button2_pin = 4;
    int button1_pressed = 0; //used to begin functioning of toy
    int button2_pressed = 0; //used to set the stepper motor at zero degrees
    int previous = 0;
    //double quarter_rot = random(4.0,8.0);
    int spinTime = 0;
    int spinTime2 = 0;
    double degreesRotated = 0;


    Stepper step_motor(steps, inPin1, inPin2, inPin3, inPin4);

    void setup()
    {
      //pins for the darlington array that control the stepper motor
      pinMode(inPin1, OUTPUT);
      pinMode(inPin2, OUTPUT);
      pinMode(inPin3, OUTPUT);
      pinMode(inPin4, OUTPUT);
      //pins that control the two modes with push buttons
      pinMode(button1_pin, INPUT);
      pinMode(button2_pin, INPUT);
      //output pins for the ADAFRUIT SOUND FX chip that stores 
      //the .OGG files used to play the sounds
      pinMode(soundPin0, OUTPUT);
      pinMode(soundPin1, OUTPUT);
      pinMode(soundPin2, OUTPUT);
      pinMode(soundPin3, OUTPUT);
      pinMode(soundPin4, OUTPUT);
      pinMode(soundPin5, OUTPUT);
      pinMode(soundPin6, OUTPUT);
      pinMode(soundPin7, OUTPUT);
      pinMode(soundPin8, OUTPUT);
      pinMode(soundPin9, OUTPUT);

      step_motor.setSpeed(10);  //8
      Serial.begin(9600);

    }
    //Used to determine a random spin time since arduino Random 
    //function only sends the same random number over and over
    // and RandomSeed() sends very similar values
    void counter() {

      if (spinTime < steps) {
        spinTime = spinTime + 1;
      }
      else
        spinTime = 0;
    }

    void rotate(int spinTime) {
      spinTime2 = 4 * spinTime;
      step_motor.step(spinTime2);
      degreesRotated = degreesRotated + (4 * spinTime * 0.176);
      if (degreesRotated < 360) {
        Serial.println(degreesRotated);
      }

      if (degreesRotated > 360 && degreesRotated < 720) {
        degreesRotated = degreesRotated - 360;
        Serial.println(degreesRotated);
      }
      if (degreesRotated > 720) {
        degreesRotated = degreesRotated - 720;
      }
    }

    //sends the corresponding pin to LOW that would result in playing the necessary sound
    void playSound(double degreesRotated) {
      if (degreesRotated > 0.00 && degreesRotated < 36) {
        digitalWrite(soundPin0, LOW);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 35.99 && degreesRotated < 72) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, LOW);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);

      }
      if (degreesRotated > 71.99 && degreesRotated < 108) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, LOW);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 107.99 && degreesRotated < 144) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, LOW);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 143.99 && degreesRotated < 180) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, LOW);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 179.99 && degreesRotated < 216) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, LOW);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 215.99 && degreesRotated < 252) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, LOW);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 251.99 && degreesRotated < 288) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, LOW);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 287.99 && degreesRotated < 324) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, LOW);
        digitalWrite(soundPin9, HIGH);
      }
      if (degreesRotated > 323.99 && degreesRotated < 360) {
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, LOW);
      }
      delay(500);
    }

    void loop() {
      // put your main code here, to run repeatedly:

      button1_pressed = digitalRead(button1_pin);
      button2_pressed = digitalRead(button2_pin);
  
    // initializes the start of the timer used to control
    // the degrees spun by the stepper motor
      counter();

      if (button1_pressed == HIGH) {
        rotate(spinTime);
        spinTime = 0;
        playSound(degreesRotated);
      }

      if (button2_pressed == HIGH) {
        step_motor.step(4);
        degreesRotated = 0.0;
        spinTime = 0.0;
  
        digitalWrite(soundPin0, HIGH);
        digitalWrite(soundPin1, HIGH);
        digitalWrite(soundPin2, HIGH);
        digitalWrite(soundPin3, HIGH);
        digitalWrite(soundPin4, HIGH);
        digitalWrite(soundPin5, HIGH);
        digitalWrite(soundPin6, HIGH);
        digitalWrite(soundPin7, HIGH);
        digitalWrite(soundPin8, HIGH);
        digitalWrite(soundPin9, HIGH);
        //
      }
    //sends every sound pin to HIGH to stop the chip from playing
    //the same sound over and over until a new degree value is found
      digitalWrite(soundPin0, HIGH);
      digitalWrite(soundPin1, HIGH);
      digitalWrite(soundPin2, HIGH);
      digitalWrite(soundPin3, HIGH);
      digitalWrite(soundPin4, HIGH);
      digitalWrite(soundPin5, HIGH);
      digitalWrite(soundPin6, HIGH);
      digitalWrite(soundPin7, HIGH);
      digitalWrite(soundPin8, HIGH);
      digitalWrite(soundPin9, HIGH);


    }