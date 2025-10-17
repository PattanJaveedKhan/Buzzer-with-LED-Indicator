# 🔔 Buzzer with LED Indicator using Arduino NANO

This project shows how to **light up an LED when the buzzer sounds**.  
It’s a basic alert system where the LED gives a **visual signal** while the buzzer provides a **sound alert** — both working together.

## 🔧 Components Used
- Arduino NANO 
- Buzzer  
- LED  
- 220Ω resistor  
- Jumper wires  
- Breadboard  

## ⚙️ Working Principle
Whenever the buzzer is activated, the LED also turns ON.  
When the buzzer is OFF, the LED remains OFF.  
This setup is used in **alarm and notification systems** for both sound and light indication.

## 🧠 Learning Outcome
- Controlling multiple outputs from one signal  
- Understanding synchronized alert systems  
- Practical GPIO handling in Arduino nano 


https://github.com/user-attachments/assets/13280593-5e9e-43d0-8f93-c7789e638daa


## 📁 Code

### 🔹 `buzzer_with_led.ino`
```cpp
int buzzer = 8;
int led = 7;

void setup() {
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(buzzer, HIGH);
  digitalWrite(led, HIGH);
  delay(1000);

  digitalWrite(buzzer, LOW);
  digitalWrite(led, LOW);
  delay(1000);
}

