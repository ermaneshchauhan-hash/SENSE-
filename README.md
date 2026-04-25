# SENSE-
SENSE is a medical assistive device which assist those patient who suffers from Parkinson's Disease that disease which creates Vibrations or Tremors in Human Body Nervous system and This Medical Gryoscope Smart Stablelized Spoon is innovative device in India which builts strong Bond between Doctors to Patients.
#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <MPU6050_light.h>
#include <ESP32Servo.h>
#include "soc/soc.h"
#include "soc/rtc_cntl_reg.h"

const char* ssid = "Spoon_Perfect_Sync";
const char* password = "password123";

WebServer server(80);
MPU6050 mpu(Wire);
Servo servoPitch; 
Servo servoRoll;  

// --- TUNING PARAMETERS ---
float alpha = 0.6;      // Responsiveness badha di (0.1 slow, 0.9 fast)
float smoothP = 90, smoothR = 90;
int offsetP = 90, offsetR = 90; // Center positions

void handleData() {
  String json = "{\"p\":" + String(smoothP - 90) + ",\"r\":" + String(smoothR - 90) + "}";
  server.send(200, "application/json", json);
}

void setup() {
  WRITE_PERI_REG(RTC_CNTL_BROWN_OUT_REG, 0); 
  Serial.begin(115200);
  Wire.begin(21, 22);
  Wire.setClock(400000); // Fast I2C mode

  if (mpu.begin() != 0) { Serial.println("MPU Error"); while (1); }
  
  Serial.println("Calibrating... DO NOT MOVE");
  delay(3000);
  mpu.calcOffsets();

  ESP32PWM::allocateTimer(0);
  servoPitch.attach(18, 500, 2400);
  servoRoll.attach(19, 500, 2400);

  WiFi.softAP(ssid, password);
  server.on("/data", handleData);
  server.on("/", []() { 
    server.send(200, "text/html", "<h1>Dashboard Active</h1><p>Connect to HighCharts plotter</p>"); 
  });
  server.begin();
}

void loop() {
  // WiFi requests process karna zaroori hai par stabilization ke beech nahi
  server.handleClient(); 

  mpu.update();

  // STABILIZATION LOGIC:
  // Agar haath 'Angle' par hai, toh servo '90 - Angle' par hona chahiye balance karne ke liye
  float targetR = offsetR - mpu.getAngleX();
  float targetP = offsetP + mpu.getAngleY(); // Direction swap karke dekhein agar galat ho toh

  // Smoothing (Low Pass Filter)
  smoothR = (alpha * targetR) + ((1.0 - alpha) * smoothR);
  smoothP = (alpha * targetP) + ((1.0 - alpha) * smoothP);

  // Direct Write (Fastest)
  servoRoll.write(constrain(round(smoothR), 40, 140)); // Range limit 40-140 safe hai
  servoPitch.write(constrain(round(smoothP), 40, 140));

  // Small delay for stability
  delay(2); 
}
