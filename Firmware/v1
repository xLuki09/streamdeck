
const uint8_t ROWS[3] = {1, 3, 2};
const uint8_t COLS[3] = {6, 5, 4};

const uint8_t ENCODER_A = 10;
const uint8_t ENCODER_B = 9;
const uint8_t ENCODER_BUTTON = 8;

const unsigned long DEBOUNCE_TIME = 25;

bool buttonState[3][3] = {};
bool lastReading[3][3] = {};
unsigned long lastDebounce[3][3] = {};

int lastEncoderState = 0;
int encoderPosition = 0;

const int8_t encoderTable[16] = {
   0, -1,  1,  0,
   1,  0,  0, -1,
  -1,  0,  0,  1,
   0,  1, -1,  0
};

bool lastEncoderButton = HIGH;
unsigned long encoderButtonDebounce = 0;

void setupMatrix() {
  for (int i = 0; i < 3; i++) {
    pinMode(ROWS[i], OUTPUT);
    digitalWrite(ROWS[i], HIGH);
    pinMode(COLS[i], INPUT_PULLUP);
  }
}

void scanMatrix() {
  for (int row = 0; row < 3; row++) {
    digitalWrite(ROWS[row], LOW);

    for (int col = 0; col < 3; col++) {
      bool reading = digitalRead(COLS[col]) == LOW;

      if (reading != lastReading[row][col]) {
        lastDebounce[row][col] = millis();
        lastReading[row][col] = reading;
      }

      if (millis() - lastDebounce[row][col] > DEBOUNCE_TIME) {
        if (reading != buttonState[row][col]) {
          buttonState[row][col] = reading;

          if (reading) {
            onButtonPressed(row, col);
          } else {
            onButtonReleased(row, col);
          }
        }
      }
    }

    digitalWrite(ROWS[row], HIGH);
  }
}

void onButtonPressed(int row, int col) {
  Serial.printf("Button pressed: Row %d, Col %d\n", row, col);
}

void onButtonReleased(int row, int col) {
}

void setupEncoder() {
  pinMode(ENCODER_A, INPUT_PULLUP);
  pinMode(ENCODER_B, INPUT_PULLUP);
  pinMode(ENCODER_BUTTON, INPUT_PULLUP);

  lastEncoderState = (digitalRead(ENCODER_A) << 1) | digitalRead(ENCODER_B);
}

void scanEncoder() {
  int currentState = (digitalRead(ENCODER_A) << 1) | digitalRead(ENCODER_B);
  int index = (lastEncoderState << 2) | currentState;
  int movement = encoderTable[index];

  encoderPosition += movement;

  if (encoderPosition >= 4) {
    onEncoderTurn(1);
    encoderPosition = 0;
  }

  if (encoderPosition <= -4) {
    onEncoderTurn(-1);
    encoderPosition = 0;
  }

  lastEncoderState = currentState;
}

void onEncoderTurn(int direction) {
  if (direction > 0) {
    Serial.println("Encoder: RIGHT");
  } else {
    Serial.println("Encoder: LEFT");
  }
}

void scanEncoderButton() {
  bool reading = digitalRead(ENCODER_BUTTON);

  if (reading != lastEncoderButton) {
    encoderButtonDebounce = millis();
  }

  if (millis() - encoderButtonDebounce > DEBOUNCE_TIME) {
    static bool buttonState = HIGH;

    if (reading != buttonState) {
      buttonState = reading;

      if (buttonState == LOW) {
        onEncoderButtonPressed();
      }
    }
  }

  lastEncoderButton = reading;
}

void onEncoderButtonPressed() {
  Serial.println("Encoder button pressed");
}

void setup() {
  Serial.begin(115200);
  setupMatrix();
  setupEncoder();
  Serial.println("Macroboard initialized!");
}

void loop() {
  scanMatrix();
  scanEncoder();
  scanEncoderButton();
}
