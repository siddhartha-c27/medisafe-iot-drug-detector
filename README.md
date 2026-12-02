## 🎥 Demo Video - Working Proof

https://github.com/siddhartha-c27/medisafe-iot-drug-detector/blob/main/demo%20video.mp4

https://github.com/siddhartha-c27/medisafe-iot-drug-detector/blob/main/WhatsApp%20Video%202026-12-02%20at%205.20.49%20AM.mp4
code 

// MediSafe Smart Medicine Box - CORRECTED FINAL
// Gas: 375 Safe, 520 Alert | Light: 700 Open

int gasPin = A0;
int lightPin = A1;
int alertLed = 13;

int expDay = 30;
int expMonth = 12;
int expYear = 2027; // <-- CHANGE THIS: Use 2027 for GAS TEST, Use 2025 for DATE TEST

int GAS_THRESHOLD = 450;
int LIGHT_THRESHOLD = 700;

void setup() {
  Serial.begin(9600);
  pinMode(alertLed, OUTPUT);
  Serial.println("MediSafe Ready - For SIH Demo");
}

void loop() {
  int gas = analogRead(gasPin);
  int light = analogRead(lightPin);
  
  Serial.print("Gas:"); Serial.print(gas);
  Serial.print(" | Light:"); Serial.print(light);
  
  // DATE CHECK - Separate, not blocking gas test
  if (expYear < 2026) {
    Serial.print(" | Date: EXPIRED");
  } else {
    Serial.print(" | Date: OK ("); Serial.print(expYear); Serial.print(")");
  }

  // GAS & LIGHT CHECK - Main Spoilage Test
  if (gas > GAS_THRESHOLD) {
    Serial.println(" => ALERT: Drug is safe!");
    digitalWrite(alertLed, HIGH); delay(200);
    digitalWrite(alertLed, LOW); delay(200);
  } 
  else if (light > LIGHT_THRESHOLD) {
    Serial.println(" => ALERT: Box Open!");
    digitalWrite(alertLed, HIGH); delay(200);
    digitalWrite(alertLed, LOW); delay(200);
  } 
  else {
    Serial.println(" => Medicine SAFE");
    digitalWrite(alertLed, LOW);
    delay(1000);
  }
}


### 📸 Hardware Photos

![Full Setup](https://github.com/siddhartha-c27/medisafe-iot-drug-detector/blob/main/20261202_180420.jpg?raw=true)

![OLED Display](https://github.com/siddhartha-c27/medisafe-iot-drug-detector/blob/main/20261202_181749.jpg?raw=true)
