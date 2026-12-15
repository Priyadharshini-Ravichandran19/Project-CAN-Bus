Complete project algorithm
1. Overall system workflow
<img width="691" height="678" alt="image" src="https://github.com/user-attachments/assets/a0df348e-0abe-4938-9ee9-c6adca629575" />
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/fc0297c7-23af-40b0-b0d3-d712eb55cded" />
<img width="739" height="550" alt="image" src="https://github.com/user-attachments/assets/4facbe3b-1cc8-4025-9cb5-6f8f979c9e7d" />

2. Algorithm – Detailed step-by-step
Phase A: System initialization

Step 1 – Initialize the hardware and software

    Switch on ESP32 #1 (transmitter).

    Switch on ESP32 #2 (receiver).

    Initialize the MCP2515 CAN controllers.

    Initialize the CAN transceivers and configure the CAN bitrate consistently.

    Establish the phone-to-transmitter Wi-Fi connection.

    Establish the receiver-to-laptop USB serial connection.

    Start the laptop Python security application.

    Load the existing XGBoost Stage 1 and Random Forest Stage 2 models.

    Load the label encoder and the Data0–Data7 feature list.

    Initialize the phone dashboard, event log, LEDs and buzzer.

    Establish the cryptographic keys, nonce/counter management and authentication parameters.

Step 2 – Wait for user input

The phone dashboard presents two main sections:

    Normal vehicle operation.

    Attack simulation.

The system waits until the user selects one of these sections.
Phase B: Normal vehicle message generation

Step 3 – Accept manual driver inputs

The user enters vehicle parameters through the phone:

    Speed.

    RPM.

    Gear position.

Example:

Parameter
	

Input

Speed
	

60 km/h

RPM
	

2500

Gear
	

3

Step 4 – Convert parameters into a CAN payload

The transmitter firmware converts the parameters into a defined 8-byte CAN payload.

For this, we must establish a documented byte mapping, including scaling, byte order and valid ranges.

For example, we might allocate bytes to speed, RPM and gear, with remaining bytes reserved for status or other signals. The actual mapping must be defined by our project rather than assumed to be the HCRL dataset's original mapping.

Step 5 – Apply cryptographic protection

    Pass the CAN message to the PAE encryption module.

    Apply AES-CTR encryption according to the selected PAE scheme.

    Generate or attach the authentication information according to the periodic AES-GCM authentication procedure.

    Add message identifiers, counters and required protocol metadata.

    Divide the secured data into multiple Classic CAN frames if it exceeds the 8-byte frame limit.

Step 6 – Transmit the message

ESP32 #1 sends the resulting CAN frames through its MCP2515 controller and TJA1050 transceiver onto the CAN bus.
Phase C: Attack message generation

Step 7 – Accept attack selection

If the user selects Attack Simulation, the phone displays four attack classes:

Attack
	

Simulation behaviour

DoS
	

Generate excessive repeated CAN messages

Fuzzy
	

Generate random or manipulated payload values

Gear
	

Generate abnormal gear-related payload patterns

RPM
	

Generate abnormal RPM-related payload patterns

Step 8 – Generate the selected attack traffic

    Read the selected attack class.

    Generate the corresponding test traffic or replay a prepared attack payload.

    Attach the appropriate CAN identifier and message metadata.

    Apply the selected security scenario.

    Transmit the generated frames through ESP32 #1.

There are two different security test cases:

    Authenticated anomalous message: A deliberately abnormal message is generated using the legitimate cryptographic credentials. This tests whether ML can detect suspicious content even when authentication succeeds.

    Unauthenticated or tampered message: A message has invalid or missing authentication information. This tests cryptographic verification.

This distinction is important because an authenticated message can still be malicious.
Phase D: CAN reception

Step 9 – Receive CAN frames

    ESP32 #2 listens to the CAN bus.

    MCP2515 receives the incoming CAN frames.

    ESP32 #2 reads the CAN identifier, DLC and data bytes.

    Each received frame is packaged with its relevant metadata.

    The frame information is transferred to the laptop through USB serial.

Step 10 – Reassemble secured messages

The laptop receives the serial data.

    Identify the start of each secured message.

    Check the message sequence number and frame ordering.

    Collect all fragments belonging to the message.

    Check whether all required fragments have arrived.

    Reconstruct the original secured data.

    Detect incomplete, malformed or timed-out messages.

Incomplete or malformed messages are recorded as communication/security errors and are not passed to the ML model as valid payloads.
Phase E: Cryptographic verification and decryption

Step 11 – Verify authentication

The laptop's PAE module performs the authentication procedure.

    Read the received authentication metadata.

    Verify the relevant counter/nonce and authentication information.

    Apply the configured AES-GCM verification procedure at the appropriate authentication interval.

    If verification fails, mark the message as unauthenticated.

    Record the failure and generate a security alert.

Step 12 – Decrypt the payload

If the message passes the applicable security checks:

    Apply AES-CTR decryption.

    Recover the original CAN payload.

    Extract the original eight data bytes.

    Check that the recovered payload has the expected format.

The ML model receives the original plaintext Data0–Data7 values, not the encrypted bytes.

Note: The precise relationship between AES-CTR processing and periodic AES-GCM verification must follow the actual PAE implementation. We should not claim that every frame has individual AES-GCM authentication if the implemented scheme authenticates periodically.
Phase F: Machine-learning intrusion detection

Step 13 – Prepare the ML input

    Extract Data0–Data7 from the decrypted CAN message.

    Arrange them in the exact feature order used during training.

    Convert the data into the expected numerical format.

    Pass the eight features to the existing XGBoost Stage 1 model.

Step 14 – Perform Stage 1 classification

XGBoost predicts one of five classes:

    DoS

    Fuzzy

    Gear

    Normal

    RPM

It also produces the prediction confidence.

Step 15 – Apply confidence-based routing

    Compare the XGBoost confidence with the configured threshold.

    If confidence is below the threshold, route the sample to Random Forest Stage 2.

    If confidence meets the threshold, retain the XGBoost prediction.

    Record both the prediction and the model used.

Our existing experiment uses a threshold of 0.70. We can retain this value initially, but must remember that the RF fallback did not significantly improve the validation results. It should not be presented as guaranteed error correction.

Step 16 – Produce the final classification

The decision engine obtains the final class:

    Normal → Normal communication.

    DoS → DoS attack detected.

    Fuzzy → Fuzzy attack detected.

    Gear → Gear attack detected.

    RPM → RPM attack detected.

Phase G: Decision and indication

Step 17 – Make the security decision

The decision engine considers both the cryptographic result and ML classification.

Condition
	

Final decision

Authentication fails
	

Security alert

Message is malformed or incomplete
	

Communication/security alert

Authentication passes and ML predicts Normal
	

Normal

Authentication passes and ML predicts an attack
	

Attack detected

Step 18 – Send the decision to ESP32 #2

The laptop sends a serial response to the receiver ESP32.

Example logical responses:

    NORMAL

    DOS_ATTACK

    FUZZY_ATTACK

    GEAR_ATTACK

    RPM_ATTACK

    AUTH_FAILURE

    INVALID_FRAME

ESP32 #2 reads the response and controls the indicators.

Step 19 – Activate physical indicators

    Normal: Green LED ON, red LED OFF, buzzer OFF.

    Attack: Red LED ON, buzzer ON, green LED OFF.

    Authentication failure: Red LED ON and a distinct alert pattern, if desired.

Phase H: Dashboard and event logging

Step 20 – Update the phone dashboard

The laptop sends the latest processed result to the phone over Wi-Fi.

For normal traffic, the dashboard displays:

    Current speed.

    Current RPM.

    Current gear.

    Message status: Normal.

    Authentication status.

    Detection result.

For malicious traffic, the dashboard displays:

    Attack classification.

    Detection time.

    Authentication status.

    ML prediction.

    Security alert.

Step 21 – Store the event log

The laptop records:

    Timestamp.

    CAN identifier.

    Received payload or secured-frame reference.

    Authentication status.

    ML classification.

    Prediction confidence.

    Stage 1 or Stage 2 decision.

    Final security status.

Step 22 – Repeat the monitoring cycle

The system continuously receives new CAN frames, processes them, updates the indicators and refreshes the phone dashboard until the user stops the demonstration.
