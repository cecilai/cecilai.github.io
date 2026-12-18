1. Project Overview

Over the past four weeks, Dylan, Matthew, and I worked together to design and build a 3D scanner. Our goal was to create a machine that could measure an object's distance from multiple angles and turn those measurements into a three-dimensional visualization on a computer.

The scanner works by combining hardware and software. The physical scanner uses an infrared (IR) distance sensor to measure how far away an object is. Two stepper motors move the sensor in different directions so it can collect measurements from multiple positions. An Arduino Uno controls the motors and reads the sensor. It then sends the measurements to a computer, where a Python program processes the information and displays the results as a 3D point cloud.

Before this project, I did not have much experience with coding or programming electronics. I understood that computers could create 3D models, but I did not know how measurements collected by a physical machine could be converted into points on a digital graph. Throughout this project, I learned how the different components communicate with each other and how programming can control something in the real world.
<img width="1170" height="1560" alt="image" src="https://github.com/user-attachments/assets/350d72e0-2bf5-4504-8ce7-4679c968a6c5" />
2. Understanding the Hardware

Before programming the scanner, we needed to understand what each physical component did and how they would work together. Our main components were an IR distance sensor, two stepper motors, an Arduino Uno, and the structure that held everything in place.

IR Distance Sensor

The IR distance sensor is responsible for measuring how far away an object is. It uses infrared light to detect objects and produces an electrical signal that the Arduino can read.

The Arduino receives this signal through an analog input pin called A0. An analog input allows the Arduino to read a range of values rather than just whether something is on or off. The program converts the sensor's reading into a voltage and then uses a mathematical formula to estimate the distance in centimeters.

The formula used in our code is:

27.86 * pow(voltage, -1.15)

This formula converts the voltage from our sensor into an estimated distance. It is specific to the sensor setup we used rather than a formula that works for every distance sensor.

Sometimes the sensor does not produce a valid reading. In our program, if the voltage is below 0.4, the Arduino records the distance as -1. Later, the Python program recognizes this value and ignores it instead of adding an invalid point to the graph.

Stepper Motors

We used two stepper motors to move the scanner. A stepper motor is a motor that rotates in small, controlled increments called steps. Unlike a motor that simply spins continuously, a stepper motor can be instructed to move a specific number of steps. This makes it useful when the scanner needs to stop at certain positions to take measurements.

The bottom motor controls the horizontal movement, which we call the pan movement. The top motor controls the vertical movement, which we call the tilt movement.

In our Arduino code, each motor step represents 1.8 degrees. The bottom motor moves through a 180-degree range, while the top motor moves the scanner down between rows. We programmed it to collect six rows of measurements, with each row separated by 9 degrees.

The scanner takes a measurement every four horizontal motor steps. Since each step represents 1.8 degrees, the sensor collects a measurement every 7.2 degrees horizontally.

Having two motors is important because a single motor would only allow the sensor to scan in one direction. By combining horizontal and vertical movement, we can collect measurements across a larger area.

3. Building the Physical Scanner

After understanding the main components, we worked on putting the scanner together. The physical structure needed to hold the motors and sensor in the correct positions while allowing them to move without interfering with one another.

I went with Mr. Raus to laser cut parts for our scanner. Laser cutting allowed us to create the physical pieces needed for the structure. I also helped other groups collect their laser-cut pieces, which gave me an opportunity to contribute to the classroom community in addition to working on our own project.

Dylan and Matthew helped with building the scanner. During construction, it was important to make sure the two motors were positioned correctly because each motor controlled a different direction of movement. The sensor also needed to be attached in a way that allowed it to measure objects as the scanner moved.

One thing I learned from the construction process is that the physical design and the programming cannot be treated as completely separate tasks. The code needs to match the way the actual scanner is built. For example, the program needs to know which motor controls horizontal movement and which one controls vertical movement.

4. Programming the Arduino

Once we had the physical components, we needed to program the Arduino so the scanner would know how to move and when to collect measurements.

An Arduino is a small computer that can control electronic components. It receives instructions from a program and uses its pins to communicate with connected devices. In our project, the Arduino acts as the controller of the entire scanner.

We used Arduino code to give the motors specific movement instructions and to read the IR sensor. The program begins by setting up the pins connected to the motors and sensor. For example, the sensor is connected to analog pin A0, while the motors use digital pins to receive their step and direction signals.

The code includes a function called stepMotor(). A function is a section of code designed to perform a particular task. Instead of writing the same motor instructions repeatedly, we created a function that tells a motor which direction to move and how many steps to take.

Another function, readDistanceCm(), reads the sensor's analog value and converts it into a distance measurement. The sendReading() function then sends the pan angle, tilt angle, and distance to the computer.

The scanning process works in a specific pattern:

The scanner starts at a 45-degree tilt.

The bottom motor moves horizontally while the sensor takes measurements.

After completing a row, the top motor moves down by five steps.

The bottom motor scans the next row in the opposite direction.

This repeats until all six rows are completed.

The top motor returns to its original position.

We used an alternating horizontal movement pattern so that the scanner could move back and forth across the scanning area instead of returning to the beginning after every row.

The Arduino also communicates with Python through something called Serial communication. Serial communication is a way for two devices to send information to each other one piece at a time. In our project, the Arduino sends information to the computer through a USB connection.

At the beginning of the scan, the Arduino sends the word start. It then sends each measurement as three comma-separated values:

pan,tilt,distance

For example, a line might look like:

36.0,9.0,24.50

This means the sensor was at a pan angle of 36 degrees, a tilt angle of 9 degrees, and measured a distance of 24.50 centimeters.

When the scan is finished, the Arduino sends the word done. This tells the Python program that it has received all the measurements.

Complete Arduino Code

// ===== 3D IR SCANNER (starts UP, tilts DOWN) =====
// Bottom motor sweeps left/right (pan), top motor tilts DOWN each row.
// Sends "start", then one line per reading: pan,tilt,distance, then "done".

// ===== PINS =====
const int ENABLE_PIN = 8;
const int PAN_STEP_PIN = 5;    // bottom motor
const int PAN_DIR_PIN  = 4;
const int TILT_STEP_PIN = 3;   // top motor
const int TILT_DIR_PIN = 2;
const int SENSOR_PIN = A0;     // white sensor wire

// ===== TILT DIRECTION =====
const int TILT_DOWN = LOW;     // if it tilts UP instead, change to HIGH

// ===== SCAN SETTINGS =====
const int PAN_STEPS    = 100;  // 100 steps = half a turn (180 degrees)
const int READ_EVERY   = 4;    // reading every 4 steps (7.2 degrees)
const int TILT_PER_ROW = 5;    // 9 degrees between rows
const int ROWS         = 6;    // keep it even
const int STEP_DELAY   = 10;   // bigger = slower
const int SETTLE_TIME  = 100;  // wait before each reading (ms)
const float DEG_PER_STEP = 1.8;

void stepMotor(int stepPin, int dirPin, int dir, int steps) {
  digitalWrite(dirPin, dir);
  for (int i = 0; i < steps; i++) {
    digitalWrite(stepPin, HIGH);
    delay(STEP_DELAY);
    digitalWrite(stepPin, LOW);
    delay(STEP_DELAY);
  }
}

float readDistanceCm() {
  int sensorValue = analogRead(SENSOR_PIN);
  float voltage = sensorValue * 5.0 / 1023.0;
  if (voltage < 0.4) return -1;          // nothing in range
  return 27.86 * pow(voltage, -1.15);
}

void sendReading(float pan, float tilt) {
  delay(SETTLE_TIME);
  float dist = readDistanceCm();
  Serial.print(pan, 1);
  Serial.print(",");
  Serial.print(tilt, 1);
  Serial.print(",");
  Serial.println(dist, 2);
}

void setup() {
  Serial.begin(9600);
  pinMode(PAN_STEP_PIN, OUTPUT);
  pinMode(PAN_DIR_PIN, OUTPUT);
  pinMode(TILT_STEP_PIN, OUTPUT);
  pinMode(TILT_DIR_PIN, OUTPUT);
  pinMode(ENABLE_PIN, OUTPUT);
  pinMode(SENSOR_PIN, INPUT);
  digitalWrite(ENABLE_PIN, LOW);

  delay(1000);
  Serial.println("start");

  for (int row = 0; row < ROWS; row++) {
    // Top row first (45 degrees up), going down to level (0 degrees)
    float tilt = (ROWS - 1 - row) * TILT_PER_ROW * DEG_PER_STEP;
    bool forward = (row % 2 == 0);

    for (int s = 0; s <= PAN_STEPS; s += READ_EVERY) {
      int panPos = forward ? s : PAN_STEPS - s;
      sendReading(panPos * DEG_PER_STEP, tilt);
      if (s < PAN_STEPS) {
        stepMotor(PAN_STEP_PIN, PAN_DIR_PIN, forward ? HIGH : LOW, READ_EVERY);
      }
    }

    if (row < ROWS - 1) {
      stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, TILT_DOWN, TILT_PER_ROW);   // tilt DOWN a row
    }
  }

  // Tilt back UP to where it started
  stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, !TILT_DOWN, TILT_PER_ROW * (ROWS - 1));
  Serial.println("done");
}

void loop() {
}

5. Programming Python and Creating the 3D Visualization

The Arduino controls the physical scanner, but we also needed a way to display the measurements on a computer. This is where Python comes in.

Python is a programming language that can be used to process information, perform calculations, and create visualizations. We used two Python libraries: PySerial and Matplotlib.

PySerial allows Python to communicate with the Arduino through a serial port.

Matplotlib allows Python to create graphs, including three-dimensional graphs.

First, the program searches for the Arduino's serial port. A serial port is the connection through which the computer communicates with the Arduino. The program looks for descriptions containing words such as "USB," "Arduino," or "CH340." If it cannot find the correct port automatically, we can enter the port manually.

Once Python connects to the Arduino, it waits until it receives the word start. It then begins reading the measurements sent by the Arduino.

The program separates each line into three values: pan, tilt, and distance. It converts these values into numbers so that it can use them in mathematical calculations. If a measurement is invalid or cannot be read correctly, the program skips it.

Converting Measurements into 3D Coordinates

This was one of the most important parts of the software because it is what turns the scanner's measurements into a 3D visualization.

The Arduino gives Python a distance and two angles. However, a 3D graph needs three coordinates for each point: X, Y, and Z.

We use trigonometry to convert the distance and angles into these coordinates:

X = distance × cos(tilt) × cos(pan)

Y = distance × cos(tilt) × sin(pan)

Z = distance × sin(tilt)

The program first converts the angles from degrees into radians. Radians are another way of measuring angles, and Python's trigonometric functions require radians instead of degrees.

After calculating X, Y, and Z, Python stores each coordinate in a separate list. Matplotlib then uses these lists to create a three-dimensional scatter plot.

A scatter plot displays individual points on a graph. In our project, each point represents one valid distance measurement taken by the scanner. When many points are displayed together, they create a point cloud that shows the scanned object's shape and position.

The graph also uses different colors to represent the Z values, helping distinguish points at different heights.

The program updates the graph while the scanner is running. When the Arduino sends done, Python finishes receiving the measurements, closes the serial connection, and displays the final visualization.

Complete Python Code

import serial
import serial.tools.list_ports
import matplotlib.pyplot as plt
from math import radians, sin, cos

# ===== HOW TO USE =====
# 1. Install the libraries once:  pip3 install pyserial matplotlib
# 2. Upload the scanner code to the Arduino, then QUIT the Arduino IDE
#    (if it's open, Python can't connect: "Resource busy").
# 3. Run:  python3 scanner3d_team.py
#
# The script tries to find the Arduino's port on its own.
# If it picks the wrong one, type your port between the quotes below.
# Find it in the Arduino IDE under Tools -> Port.
# Mac example: '/dev/cu.usbserial-130'   Windows example: 'COM3'
port = ''
baudrate = 9600   # must match Serial.begin() in the Arduino code

# Auto-find the Arduino port if none was typed in
if port == '':
    for p in serial.tools.list_ports.comports():
        name = (p.device + ' ' + str(p.description)).lower()
        if 'usb' in name or 'arduino' in name or 'ch340' in name:
            port = p.device
            break

if port == '':
    print('!!! Could not find the Arduino. Plug it in, or type the port into the script. !!!')
    exit()

print('Using port:', port)
ser = serial.Serial(port, baudrate, timeout=None)

# Lists to store the 3D points
x_coords = []
y_coords = []
z_coords = []

# Set up a live 3D plot
plt.ion()
plot_fig = plt.figure()
plot_axes = plot_fig.add_subplot(projection='3d')


def redraw():
    plot_axes.cla()
    plot_axes.scatter(x_coords, y_coords, z_coords, c=z_coords, cmap='viridis', s=8)
    plot_axes.set_xlabel('X (cm)')
    plot_axes.set_ylabel('Y (cm)')
    plot_axes.set_zlabel('Z (cm)')
    plt.pause(0.01)


# Opening the port restarts the Uno, so the scan begins on its own.
# Read lines until we receive the word 'start'
print('Waiting for the Arduino to start...')
while True:
    data_str = ser.readline().decode(errors='ignore')
    if 'start' in data_str:
        break
print('Scanning!')

count = 0
while True:
    data_str = ser.readline().decode(errors='ignore').strip()

    # If this line contains 'done', the scan is finished
    if 'done' in data_str:
        break

    # Each line looks like 'pan,tilt,distance', for example '36.0,9.0,24.50'
    try:
        pan_str, tilt_str, dist_str = data_str.split(',')
        pan = float(pan_str)
        tilt = float(tilt_str)
        dist = float(dist_str)
    except ValueError:
        print('Skipped a bad line:', data_str)
        continue

    # -1 means the sensor saw nothing in range, so skip it
    if dist < 0:
        continue

    # Convert from angles + distance to X, Y, Z
    # (trig functions need radians, not degrees)
    p = radians(pan)
    t = radians(tilt)
    x = dist * cos(t) * cos(p)
    y = dist * cos(t) * sin(p)
    z = dist * sin(t)

    print(f'Pan: {pan}  Tilt: {tilt}  Dist: {dist:.1f}  ->  X: {x:.1f}  Y: {y:.1f}  Z: {z:.1f}')

    x_coords.append(x)
    y_coords.append(y)
    z_coords.append(z)

    # Update the plot every 5 points (updating every point is slow)
    count += 1
    if count % 20 == 0:
        redraw()

ser.close()
print(f'Done! Got {len(x_coords)} points.')

# Show the final plot and keep the window open
if x_coords:
    redraw()
plt.ioff()
plt.show()

6. Difficulties and Problem-Solving

One of the biggest challenges during this project was understanding how the hardware and software needed to work together. It was not enough for the motors to move or for the sensor to collect measurements separately. We needed the Arduino to control the scanner, collect accurate readings, and send information in a format that Python could understand.

Another challenge was understanding how the distance and angles could become three-dimensional coordinates. At first, the measurements were simply numbers. I had to learn how trigonometry could be used to calculate the position of each point in space. This helped me understand how the computer could create a 3D visualization from information collected by a physical machine.

We also needed to make sure the Arduino and Python programs could communicate. Both programs use a baud rate of 9600, which means they need to send and receive information at the same communication speed. Another issue addressed in our Python instructions was that the Arduino IDE should be closed after uploading the code because it can keep the serial port occupied. If another program is already using the port, Python may not be able to connect.

The sensor also needed to account for invalid readings. Instead of allowing an invalid measurement to appear in the visualization, we programmed the Arduino to send -1 and Python to skip that value.

Through these challenges, I learned that a project like this requires more than just connecting wires and writing code. Each part needs to work correctly with the others. Even a small issue in communication or calculations can affect the final result.

7. AI Use and Learning Resources

I used Claude AI as a programming resource throughout the project. Since I did not have much previous experience with Arduino or Python, I needed help understanding how to write code that could control the scanner and process its measurements.

I used Claude to help with the Arduino program, including how to control the stepper motors, read the IR sensor, and send measurements through Serial communication. I also used it to help with the Python program, especially how to receive information from the Arduino, separate the measurements, convert angles and distances into coordinates, and display the results in a 3D graph.

AI was especially useful because it helped explain programming concepts that were unfamiliar to me. Instead of only looking at code, I could ask what certain sections did and understand why they were necessary. I learned that using AI can make it easier to approach something new, but I still need to understand how the code works and how it connects to the physical project.

Programming tools and resources:

Claude AI: https://claude.ai/

Arduino documentation: https://docs.arduino.cc/

Python documentation: https://docs.python.org/3/

PySerial documentation: https://pyserial.readthedocs.io/

Matplotlib documentation: https://matplotlib.org/stable/

The main software tools used were Arduino IDE, Python, PySerial, and Matplotlib.

8. Groupwork and Classroom Community

I worked with Dylan and Matthew throughout this four-week project. We collaborated on building the scanner and bringing the different components together. Since the project involved physical construction, electronics, and programming, communication was important. We needed to make sure that the motors, sensor, and software all worked together to achieve the same goal.

Dylan and Matthew helped with building the scanner, and I also contributed to the physical construction process. I went with Mr. Raus to laser cut parts for our project. This gave me a better understanding of how the physical pieces were made and how they would fit into the final structure.

I also helped other groups collect their laser-cut pieces. Even though I was focused on completing our own scanner, I wanted to contribute to the classroom community when other groups needed help.

This project showed me how important collaboration is when working on something complicated. Everyone's work contributes to the final result, and being able to communicate and help one another makes the process easier.

9. Final Results

By the end of the four weeks, we successfully built a working 3D scanner for the classroom. The scanner can move the IR sensor horizontally and vertically, collect distance measurements, send the information to a computer, and display the measurements as a 3D point cloud.

The final system combines several different processes:

The stepper motors move the scanner to different positions.

The IR sensor measures the distance to an object.

The Arduino reads the sensor and sends the angles and distance to the computer.

Python receives the information and calculates the X, Y, and Z coordinates.

Matplotlib displays the calculated coordinates as a 3D point cloud.

Seeing all of these parts work together was one of the most rewarding parts of the project. Something that started as individual pieces of hardware and separate sections of code became a functioning machine.

10. Reflection: What I Learned

One of the biggest things I learned from this project was how hardware and software can work together to solve a real problem. Before this project, I did not know much about programming or how an Arduino could control motors and sensors. I also did not understand how measurements collected in the real world could be converted into a digital 3D visualization.

I learned about stepper motors, infrared sensors, analog readings, Serial communication, Python libraries, and using trigonometry to calculate coordinates. More importantly, I learned how these concepts connect to one another. The sensor collects information, the Arduino organizes and sends it, and Python processes it to create the final visualization.

I also learned that programming is not just about writing lines of code. It involves understanding what you want the machine to do, breaking the process into smaller steps, and making sure every part works together. Using Claude helped me learn concepts that I would have struggled to understand on my own, but I also realized that I need to understand the purpose of the code instead of blindly relying on it.

Overall, I am proud that Dylan, Matthew, and I were able to build a functioning 3D scanner. This project challenged me because I started with limited coding experience, but by the end, I understood much more about how sensors, motors, programming, and data visualization can be combined to create something useful.
