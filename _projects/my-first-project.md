---
title: "Arduino Reaction Speed Game"
excerpt: "Test how fast you can react when an LED lights up using an Arduino, push button, and buzzer."
toc: true
toc_sticky: true
---

My project is an Arduino Reaction Speed Game. The aim is to test how fast a person can react when an LED lights up. The game uses an Arduino, an LED, a push button, and a buzzer. I built this project to learn more about Arduino programming, electronics, and how input and output components work together.

## Project Demo
<video src="https://github.com/user-attachments/assets/e43a951d-2509-4d68-9cd4-36dd7a583a66" controls width="100%"></video>

## How It Works
1. The player presses the push button to start the game.
2. The Arduino waits for a random amount of time between 2 and 5 seconds.
3. The LED connected to pin D8 turns ON to signal GO.
4. The buzzer connected to pin D9 makes a sound.
5. The player presses the button as quickly as possible.
6. The Arduino calculates the reaction time in milliseconds.
7. The result appears in the Serial Monitor.

## Components Used
* **Microcontroller:** Arduino Uno
* **LED:** Red LED (Pin D8)
* **Resistor:** 1kΩ resistor
* **Input:** Push button (Pin D2)
* **Output:** Piezo buzzer (Pin D9)
* **Prototyping:** Breadboard and jumper wires

## My Code
// Reaction Speed Game

// Pins
const int ledPin = 8;
const int buttonPin = 2;
const int buzzerPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);

  Serial.begin(9600);
  randomSeed(analogRead(A0));

  Serial.println("REACTION SPEED GAME!");
  Serial.println("Press the button to start.");
}

void loop() {
  digitalWrite(ledPin, LOW);
  noTone(buzzerPin);

  // Wait for start press
  while (digitalRead(buttonPin) == HIGH) {
  }

  delay(50);

  // Wait for button release
  while (digitalRead(buttonPin) == LOW) {
  }

  Serial.println("WAIT FOR THE LIGHT...");

  // Random waiting time
  delay(random(2000, 5000));

  // GO!
  Serial.println("GO!");
  digitalWrite(ledPin, HIGH);
  tone(buzzerPin, 1000, 300);

  unsigned long startTime = millis();

  // Wait for button press
  while (digitalRead(buttonPin) == HIGH) {
  }

  unsigned long reactionTime = millis() - startTime;

  digitalWrite(ledPin, LOW);
  noTone(buzzerPin);

  // Display reaction time
  Serial.print("YOUR REACTION TIME: ");
  Serial.print(reactionTime);
  Serial.println(" ms");

  delay(2000);

  Serial.println("PRESS TO PLAY AGAIN!");
}
