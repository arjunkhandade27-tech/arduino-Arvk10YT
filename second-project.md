---
title: "Arduino Ultrasonic Sonar Scanner"
excerpt: "Sweep an ultrasonic sensor across 20° to 160° to detect objects and trigger LED and buzzer alerts."
toc: true
toc_sticky: true
---

## Components Used
* **Microcontroller:** Arduino Uno
* **Ultrasonic Sensor:** HC-SR04 (Trig on Pin 7, Echo on Pin 8)
* **Servo Motor:** SG90 micro servo (Pin 10) with a steady external power supply and shared GND
* **LEDs:** Green LED (Pin 2), Yellow LED (Pin 4), and Red LED (Pin 5), each with a current-limiting resistor
* **Buzzer:** Piezo buzzer (Pin 9)
* **Power & Wiring:** Breadboard, jumper wires, USB cable, and external power supply for the servo

## How It Works
1. The SG90 servo on pin 10 steps across angles from 20° to 160° and back.
2. At each angle, the HC-SR04 ultrasonic sensor (`Trig` on pin 7, `Echo` on pin 8) takes distance readings and filters out noise using a median sample and a small threshold buffer.
3. Distances above 40 cm (or with no echo) light the green LED on pin 2 and keep the buzzer off.
4. Distances between 16 cm and 40 cm light the yellow LED on pin 4 and sound a medium-zone buzzer pulse on pin 9.
5. Distances at or below 15 cm light the red LED on pin 5 and sound a faster/higher close-range buzzer alert on pin 9.
6. A shared ground and steady power supply keep the servo, sensor, LEDs, and buzzer running without voltage drops or erratic switching.
7. Each angle, distance, and zone is printed to the Serial Monitor[cite: 1, 2, 3].

## Arduino Code
```cpp
#include <Servo.h>

Servo scannerServo;

// Pins
const int servoPin = 10;
const int trigPin = 7;
const int echoPin = 8;
const int buzzerPin = 9;

// 3 LEDs
const int farLedPin = 2;   // Green (far / clear)
const int midLedPin = 4;   // Yellow (medium range)
const int closeLedPin = 5; // Red (close range)

// Distance thresholds (cm) + buffer to prevent rapid flipping
const int closeThresholdCm = 15;
const int midThresholdCm = 40;
const int hysteresisCm = 2;

// Set true for a passive piezo buzzer, false for an active buzzer
const bool BUZZER_IS_PASSIVE = true;

int currentZone = 0; // 0 = far/no-echo, 1 = medium, 2 = close
unsigned long lastBeepMs = 0;
unsigned long beepEndMs = 0;
bool beepActive = false;

void setup() {
  scannerServo.attach(servoPin);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);

  pinMode(farLedPin, OUTPUT);
  pinMode(midLedPin, OUTPUT);
  pinMode(closeLedPin, OUTPUT);

  digitalWrite(buzzerPin, LOW);
  Serial.begin(9600);
}

int readSingleDistanceCm() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH, 30000);
  if (duration == 0) {
    return -1;
  }
  int cm = (duration * 0.0343) / 2.0;
  if (cm < 2 || cm > 400) {
    return -1;
  }
  return cm;
}

int readFilteredDistanceCm() {
  const int samples = 3;
  int vals[3];
  int validCount = 0;

  for (int i = 0; i < samples; i++) {
    int d = readSingleDistanceCm();
    if (d > 0) {
      vals[validCount++] = d;
    }
    if (i < samples - 1) {
      delay(15);
    }
  }

  if (validCount == 0) {
    return -1;
  }

  for (int i = 0; i < validCount - 1; i++) {
    for (int j = i + 1; j < validCount; j++) {
      if (vals[j] < vals[i]) {
        int tmp = vals[i];
        vals[i] = vals[j];
        vals[j] = tmp;
      }
    }
  }

  return vals[validCount / 2];
}

int getStableZone(int distCm, int prevZone) {
  if (distCm < 0) {
    return 0;
  }

  if (prevZone == 2) {
    if (distCm > closeThresholdCm + hysteresisCm) {
      return (distCm > midThresholdCm) ? 0 : 1;
    }
    return 2;
  }

  if (prevZone == 1) {
    if (distCm <= closeThresholdCm - hysteresisCm) {
      return 2;
    }
    if (distCm > midThresholdCm + hysteresisCm) {
      return 0;
    }
    return 1;
  }

  if (distCm <= closeThresholdCm) {
    return 2;
  }
  if (distCm <= midThresholdCm) {
    return 1;
  }
  return 0;
}

void updateLeds(int zone) {
  digitalWrite(farLedPin, zone == 0 ? HIGH : LOW);
  digitalWrite(midLedPin, zone == 1 ? HIGH : LOW);
  digitalWrite(closeLedPin, zone == 2 ? HIGH : LOW);
}

void updateBuzzer(int zone) {
  unsigned long now = millis();

  if (beepActive && now >= beepEndMs) {
    beepActive = false;
    if (BUZZER_IS_PASSIVE) {
      noTone(buzzerPin);
    } else {
      digitalWrite(buzzerPin, LOW);
    }
  }

  if (zone == 0) {
    beepActive = false;
    if (BUZZER_IS_PASSIVE) {
      noTone(buzzerPin);
    }
    digitalWrite(buzzerPin, LOW);
    return;
  }

  unsigned long intervalMs = (zone == 2) ? 240 : 650;
  unsigned long durationMs = (zone == 2) ? 90 : 50;

  if (!beepActive && (now - lastBeepMs >= intervalMs)) {
    lastBeepMs = now;
    beepEndMs = now + durationMs;
    beepActive = true;

    if (BUZZER_IS_PASSIVE) {
      int freq = (zone == 2) ? 1500 : 1000;
      tone(buzzerPin, freq);
    } else {
      digitalWrite(buzzerPin, HIGH);
    }
  }
}

void scanAngle(int angle) {
  scannerServo.write(angle);
  delay(90);

  int distCm = readFilteredDistanceCm();
  currentZone = getStableZone(distCm, currentZone);

  updateLeds(currentZone);
  updateBuzzer(currentZone);

  Serial.print("Angle: ");
  Serial.print(angle);
  Serial.print(" deg | Distance: ");
  if (distCm < 0) {
    Serial.print("No echo");
  } else {
    Serial.print(distCm);
    Serial.print(" cm");
  }
  Serial.print(" | Zone: ");
  Serial.println(currentZone);
}

void loop() {
  for (int angle = 20; angle <= 160; angle += 5) {
    scanAngle(angle);
  }

  for (int angle = 160; angle >= 20; angle -= 5) {
    scanAngle(angle);
  }
}
```
