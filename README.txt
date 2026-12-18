SMART CAMPUS PARKING SYSTEM — GUI FRONTEND

This version adds a Java Swing graphical interface. It has no backend, database,
server, or internet dependency. Parking data is stored in memory and resets
when the application closes.

Files:
  Main.java       Swing dashboard and user interface
  ParkingLot.java Existing parking rules, updated with GUI-friendly return values
  Vehicle.java    Vehicle data and parking duration

Run:
  1. Open this folder in VS Code or IntelliJ.
  2. Ensure a JDK is installed.
  3. Compile: javac Vehicle.java ParkingLot.java Main.java
  4. Run:     java Main

Slot allocation remains the same:
  Bike: 1–10 | Car: 11–20 | EV: 21–25
