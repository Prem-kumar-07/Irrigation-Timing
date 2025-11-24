💧 Java Irrigation Management Utility

This repository contains a simple Java program designed to demonstrate the decision-making logic for smart irrigation systems. The utility determines the optimal time and amount for irrigation for various crops based on real-world agricultural metrics.

The entire logic is contained within the IrrigationTiming.java file, which includes supporting data model classes.

⚙️ Logic and Methodology

The program uses the Threshold Method based on two primary agricultural indicators to trigger irrigation:

Soil Moisture Deficit (SMD): The amount of water (in millimeters, mm) the soil is currently lacking to reach its optimum capacity.

Cumulative Evapotranspiration (ETc): The total amount of water consumed by the crop since the last irrigation event.

Decision Criteria:

Irrigation is recommended if EITHER of the following conditions is met for a specific crop:

SMD Check: The currentSMD exceeds the crop's predefined smdThreshold.

ETc Check: The cumulativeETc meets or exceeds the crop's predefined etThreshold.

The recommended amount of water to apply is based on the current deficit or consumption, capped at the crop's maxIrrigationDepth to prevent waste or soil saturation.

📁 Code Structure

The program is organized using three classes:

Class

Purpose

Key Attributes

Crop

Defines the static, required water parameters for a crop type.

smdThreshold, etThreshold, maxIrrigationDepth

SensorData

Represents the real-time input data from field sensors.

currentSMD, cumulativeETc

IrrigationChecker

Contains the static method (checkNeed) for executing the decision logic.

N/A

IrrigationTiming

The main execution class; defines the data and prints the results.

Contains main method.

🚀 How to Run

Prerequisites

Java Development Kit (JDK) 8 or newer installed.

Execution

Save the Code: Save the complete Java code into a single file named IrrigationTiming.java.

Compile: Open your terminal or command prompt and compile the Java source file:

javac IrrigationTiming.java


Run: Execute the compiled class:

java IrrigationTiming


📊 Example Output

The program will output a formatted table showing the irrigation status for each defined crop, based on the simulated sensor data:

--- Crop Irrigation Status ---
CROP       | IRRIGATION NEEDED    | REASON                                                                   | AMOUNT (mm)    
----------------------------------------------------------------------------------------------------------------------------------------------------
Corn       | YES                  | SMD (45.0 mm) exceeds threshold (40.0 mm).                               | 45.0           
Wheat      | YES                  | Cumulative ET (36.0 mm) exceeds threshold (35.0 mm).                     | 36.0           
Tomato     | NO                   | Conditions met. No irrigation needed.                                    | 0.0           
