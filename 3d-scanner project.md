1. Project Overview

1. Project Overview
Over the past four weeks, my group, consisting of Dylan, Matthew, and me, worked on designing, constructing, and programming a functioning 3D scanner using an infrared distance sensor, two stepper motors, an Arduino Uno, and Python. The main objective of our project was to create a machine that could collect information about the shape and position of an object and translate that information into a three-dimensional digital visualization.

Our project combined several different areas of technology, including mechanical engineering, electronics, computer programming, mathematics, and data visualization. Although each of these areas served a different purpose, they all needed to work together in order for our scanner to function properly.

At the beginning of the project, I had a relatively basic understanding of how 3D scanners worked. I originally assumed that a scanner would need a camera to capture the appearance of an object. I did not realize that it was possible to reconstruct the shape of an object by collecting individual distance measurements from different angles.

As I progressed through the project, I learned that a scanner does not necessarily need to capture an entire image at once. Instead, it can gradually collect hundreds of individual measurements and use mathematical equations to determine where each measurement belongs in three-dimensional space.

Our scanner was designed to move an infrared sensor horizontally and vertically while recording the distance between the sensor and the object in front of it. The Arduino was responsible for controlling these movements and collecting the measurements. The measurements were then transferred to a computer, where Python processed the data and created a three-dimensional point cloud.

Throughout the project, I wanted to develop a better understanding of not only how to construct the scanner but also why each component was necessary. Since I had limited experience with programming, this project gave me an opportunity to learn about the relationship between physical hardware and computer software.

One of the most important aspects of the project was understanding that building the physical scanner was only one part of the process. Even if the structure was completely assembled, it would not be useful without a program that could control the motors, interpret the sensor's readings, and communicate with the computer.
<img width="1170" height="1560" alt="image" src="https://github.com/user-attachments/assets/350d72e0-2bf5-4504-8ce7-4679c968a6c5" />
Writing

Innovator Journal: 3D IR Scanner
1. Project Overview
Over the past four weeks, my group, consisting of Dylan, Matthew, and me, worked on creating a 3D scanner using an infrared distance sensor, two stepper motors, an Arduino Uno, and Python. Our goal was to build a machine that could scan an object by measuring the distance between the sensor and the object from different angles. We then wanted to take those measurements and turn them into a three-dimensional visualization on a computer.

At the beginning of this project, I did not fully understand how a distance sensor could be used to create a 3D image. I originally thought that a scanner would need some type of camera to capture the shape of an object. However, through this project, I learned that a scanner can create a representation of an object by collecting many individual distance measurements and using mathematical calculations to determine where each measurement belongs in three-dimensional space.

The project involved several different parts, including designing and assembling the physical structure, laser cutting the pieces, connecting the electrical components, programming the Arduino, and creating a visualization using Python. Each part was important because the scanner would not work properly if even one of these systems was missing.

[Insert picture of the fully assembled scanner here.]

2. Understanding the Hardware
Infrared Distance Sensor
One of the most important components of our scanner was the infrared distance sensor. The purpose of the sensor was to determine how far away an object was from the scanner. Without the sensor, the motors would still be able to move, but the scanner would have no way of collecting information about the object.

The infrared sensor works by emitting infrared light and detecting the light that reflects back from a surface. Infrared light is not visible to the human eye, but the sensor can detect it and produce an electrical signal that changes depending on the distance of the object.

One thing that I found particularly interesting about the sensor was that it did not directly provide us with a distance in centimeters. Instead, it produced an analog electrical signal that needed to be interpreted by the Arduino.

We connected the sensor's signal wire to the A0 analog input on the Arduino. This allowed the Arduino to read the electrical signal and assign it a numerical value.

The Arduino's analog input converted the signal into a number between 0 and 1023. However, this number did not directly represent the distance of the object. We first needed to convert the analog reading into voltage and then use a mathematical formula to estimate the distance.

The formula used in our program was:
\[
d=27.86V^{-1.15}
\]
In this equation, \(V\) represents the voltage produced by the sensor, and \(d\) represents the estimated distance in centimeters.

Through this process, I learned that sensors do not always provide information in the exact form that we need. Instead, we often have to process and interpret their signals before the information becomes useful.

Our program also included a condition that returned a value of -1 when the voltage was below 0.4 volts. This was important because the sensor could sometimes detect an object outside its intended measuring range. Rather than including these readings in the final visualization, the program could identify and exclude them.

Understanding this part of the project helped me recognize that collecting data is not always as straightforward as connecting a sensor to a computer. We also need to understand the limitations of the sensor and determine how to interpret its measurements correctly.
Stepper Motors
Another essential part of our scanner was the two stepper motors. We needed two motors because we wanted the infrared sensor to move in two different directions.

The bottom motor controlled the horizontal movement of the scanner, which we referred to as pan. The top motor controlled the vertical movement, which we referred to as tilt.

The combination of these two movements allowed the scanner to collect measurements across a larger area instead of measuring only one fixed point.

A stepper motor works by moving in controlled increments called steps. Unlike a motor that simply spins continuously, a stepper motor allows us to control how far it moves by determining how many steps it should take.

This was particularly important for our project because the scanner needed to know the approximate angle at which every measurement was collected. If the motor moved without keeping track of its position, the computer would have difficulty determining where the measured points belonged in three-dimensional space.

Our program was designed around a step size of 1.8 degrees. By multiplying the number of steps by 1.8, the program could calculate the angle of the sensor.

For example, if the motor moved five steps, the calculated change in angle would be:
\[
5(1.8^\circ)=9^\circ
\]
This allowed us to create a consistent scanning pattern in which the sensor moved through a specific angle before collecting another measurement.

The bottom motor was responsible for scanning across a horizontal range of 180 degrees. After the scanner completed one horizontal row, the top motor moved downward so that the scanner could begin collecting measurements at a different vertical angle.

Through working with the motors, I learned how important precision and consistency are in engineering. Even a relatively small difference between the expected movement and the actual movement of the motor could affect the accuracy of the final visualization.
Arduino Uno
The Arduino Uno acted as the central controller of our scanner. It connected the different electronic components and allowed them to communicate with one another.

The Arduino had three primary responsibilities:
- Controlling the movement of the stepper motors.
- Reading and processing the infrared sensor's measurements.
- Sending the collected information to the computer.
Before this project, I did not fully understand how an Arduino could coordinate several electronic components at the same time. Through working on the scanner, I learned that the Arduino follows a sequence of instructions that determines when each component should perform a particular action.

For example, the Arduino needed to move the sensor to a specific angle, wait for the movement to settle, collect a distance measurement, and send that measurement to the computer. It then needed to repeat the same process at the next angle.

The Arduino also needed to communicate with Python through serial communication. This allowed the information collected by the physical scanner to become available to the computer.

Understanding the role of the Arduino helped me see how hardware and software are connected. The Arduino was essentially the link between the physical movement of the scanner and the digital information that appeared on the computer.

[Insert a close-up picture of the infrared sensor, motors, and Arduino here.]

Figure 2. The electronic and mechanical components responsible for collecting and processing measurements.
3. Building the Physical Scanner
Before we could begin collecting measurements, we needed to construct a physical structure that could hold the different components of the scanner together.

The structure needed to support both stepper motors and the infrared sensor while allowing the motors to move freely. It was important that the scanner remained stable because unnecessary movement could affect the accuracy of the measurements.

Dylan, Matthew, and I worked together to assemble the scanner. One of my main contributions to the physical construction process was working with Mr. Raus to laser cut the pieces that we needed for the structure.

Working with the laser cutter allowed me to better understand how digital designs can be transformed into physical objects. The laser cutter provided a way to create pieces with precise dimensions, which was especially useful because the different components needed to fit together.

While working with Mr. Raus, I also helped collect laser-cut pieces for other groups in the classroom. This gave me an opportunity to contribute to projects beyond my own group and helped me become more involved in the classroom community.

One important consideration during construction was the placement of the infrared sensor. The sensor needed to be positioned so that it could move with the motors and measure objects in the direction it was facing.

The bottom motor needed to support the horizontal movement of the scanner, while the upper motor needed to control the vertical angle of the sensor. The structure therefore needed to allow both movements without the different components interfering with one another.

I also learned that the physical structure of a machine can directly influence the accuracy of its software. Our program assumed that the motors were moving through specific angles. If the structure was unstable or the sensor was not securely attached, the actual direction of the sensor might not match the angle recorded by the program.

This helped me understand why mechanical design is such an important part of engineering. A machine cannot rely entirely on accurate programming if its physical components are not properly assembled.

Working with Dylan and Matthew also gave me experience collaborating on a project that required several different stages of construction. We needed to work toward the same final goal while making sure that the physical scanner could eventually function with the electronic components and programming.

[Insert a picture of the laser-cut pieces or the scanner during construction here.]

Figure 3. The laser-cut components used to construct the physical structure of the scanner.
4. Programming the Arduino
Understanding the purpose of the Arduino code
One of the most challenging parts of this project was programming the Arduino. Since I do not have much experience with coding, I initially found it difficult to understand how a relatively long program could control the entire scanner.

Rather than trying to understand every line of code at once, I divided the program into smaller sections. I focused on understanding the purpose of each section before examining how the different sections worked together.

The Arduino code needed to accomplish several tasks in a specific order. It needed to initialize the electronic components, control the motors, collect distance measurements, calculate the angles of the sensor, and transmit the information to the computer.

The program also needed to repeat these tasks throughout the scanning process without requiring us to manually control every movement of the scanner.
Setting up the Arduino pins
At the beginning of the program, we defined the pins that connected the Arduino to the motors and the infrared sensor.

The bottom motor used pin 5 as its step pin and pin 4 as its direction pin. The top motor used pin 3 as its step pin and pin 2 as its direction pin. The enable pin was connected to pin 8, and the infrared sensor was connected to analog pin A0.

Defining these pins was necessary because the Arduino needed to know which electronic component it was communicating with. Each pin had a specific responsibility within the program.

The step pin controlled when the motor moved, while the direction pin controlled the direction in which the motor moved. The enable pin controlled whether the motor drivers were enabled.

I learned that assigning names to the pins made the program easier to understand. For example, instead of repeatedly referring to pin 5, we could use the name PAN_STEP_PIN. This made it clearer that the pin was associated with the horizontal movement of the scanner.

It also made the code easier to modify. If a component needed to be connected to a different pin, we could change its assigned pin number at the beginning of the program rather than changing every individual line that referred to it.
Controlling the stepper motors
We created a function called stepMotor() to control the movement of the motors.

The function accepted four pieces of information: the step pin, the direction pin, the direction of movement, and the number of steps the motor should take.

The function first determined the direction in which the motor should move. It then used a loop to repeatedly send signals to the motor's step pin.

The loop turned the step signal on and off, with a delay between each change. Each repetition represented one commanded motor step.

The program used a variable called STEP_DELAY to control the amount of time between these signals. A longer delay would make the motor move more slowly, while a shorter delay would allow it to move more quickly.

This helped me understand the purpose of functions in programming. Instead of rewriting the same instructions every time we wanted to move a motor, we could create one function and use it throughout the program.

For example, the same function could control the bottom motor during a horizontal scan and the top motor when the scanner needed to move to the next row.

The ability to reuse functions made the program more organized and reduced unnecessary repetition.
Converting sensor readings into distance
Another important function in our Arduino program was readDistanceCm().

This function was responsible for reading the analog signal from the infrared sensor and converting it into an estimated distance.

The first step was to use analogRead() to collect the sensor's numerical reading. The program then converted this reading into voltage using the following calculation:
\[
V=\frac{\text{sensor reading}\times5.0}{1023.0}
\]
The calculation was necessary because the Arduino represented the analog signal using a numerical value between 0 and 1023.

After calculating the voltage, the program applied the distance formula:
\[
d=27.86V^{-1.15}
\]
The program also checked whether the voltage was below 0.4 volts. If it was, the function returned -1 instead of calculating a distance.

This allowed us to distinguish between valid measurements and measurements that were potentially outside the sensor's intended range.

I learned that processing data often requires several intermediate steps. Initially, I thought the Arduino would simply receive a distance measurement from the sensor. However, I discovered that the program needed to interpret the electrical signal before the measurement could be used.

This was an important connection between the electronic and mathematical aspects of our project. The sensor collected physical information, but the Arduino needed mathematical calculations to translate that information into a useful measurement.
Sending measurements to the computer
After the Arduino calculated a distance, it needed to send that information to the computer.

We created a function called sendReading() that collected a distance measurement and transmitted three values:
- The horizontal angle, or pan.
- The vertical angle, or tilt.
- The estimated distance in centimeters.
The Arduino separated these values with commas so that Python could identify and process them individually.

For example, a measurement could appear as:
36.0,9.0,24.50
This would represent a pan angle of 36 degrees, a tilt angle of 9 degrees, and an estimated distance of 24.50 centimeters.

The program also included a short waiting period before collecting each measurement. This gave the scanner time to settle after moving the motor.

I learned that communication between two programs requires a consistent format. Even if the Arduino collected accurate measurements, Python would not be able to process them correctly if the information was not organized in a recognizable way.
Developing the scanning pattern
One of the most important parts of our Arduino program was the scanning pattern.

The scanner was designed to begin at an upward tilt of 45 degrees and gradually move downward until it reached a tilt of zero degrees.

We used six horizontal rows of measurements. The vertical angle changed by nine degrees between each row.

The bottom motor moved the sensor across a horizontal range of 180 degrees. The program collected a measurement every four motor steps, which corresponded to approximately 7.2 degrees.

Instead of returning the motor to its original position after every row, the scanner alternated its direction. It scanned in one direction during the first row and in the opposite direction during the next row.

This created a back-and-forth scanning pattern.

The alternating movement was useful because it allowed the scanner to continue collecting measurements as it moved across each row. Otherwise, the scanner would have needed to return to its starting position before beginning another row, which would have increased the amount of time required for the scan.

The program used a variable called forward to determine whether the scanner should move in the forward or reverse direction.

The program also calculated the tilt angle for each row based on the row number. This meant that the scanner could automatically determine its expected vertical angle without requiring us to manually enter a different angle for every row.

After the scanner completed all six rows, the top motor returned to its original tilt position. The Arduino then sent the word done to the computer to indicate that the scanning process had finished.

Through understanding this section of the code, I learned how loops and conditional statements can be used to automate a repetitive physical process. Instead of manually controlling hundreds of individual measurements, the program could perform the entire scanning sequence automatically.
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
      stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, TILT_DOWN, TILT_PER_ROW);
    }
  }

  // Tilt back UP to where it started
  stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, !TILT_DOWN, TILT_PER_ROW * (ROWS - 1));
  Serial.println("done");
}

void loop() {
}
5. Programming Python and Creating the 3D Visualization
Understanding the purpose of Python
After programming the Arduino to control the scanner and collect measurements, the next part of our project was developing a way to visualize the collected data.

The Arduino could provide us with numerical information about the distance and angle of each measurement. However, a list of numbers alone would not allow us to easily recognize the shape of an object.

This was where Python became an essential part of our project.

Python allowed us to receive the measurements from the Arduino, organize the information, perform mathematical calculations, and display the results as a three-dimensional point cloud.

A point cloud is a collection of individual points positioned within three-dimensional space. Each point represents a measurement collected by the scanner.

As the scanner collected more measurements, the point cloud gradually developed a representation of the object in front of it.
Installing the necessary libraries
Our Python program required several libraries to communicate with the Arduino and create the visualization.

We used PySerial to establish communication between the Arduino and the computer. We also used Matplotlib to create the three-dimensional graph.

Additionally, we imported mathematical functions from Python's math module, including sine, cosine, and the function for converting degrees into radians.

The libraries could be installed using the following command:
pip3 install pyserial matplotlib
Learning about libraries helped me understand that programmers do not necessarily need to create every function from the beginning. Instead, they can use existing libraries that contain tools developed for specific purposes.

In our project, PySerial provided functions for reading information from the Arduino, while Matplotlib provided functions for organizing and displaying the data visually.
Establishing serial communication
One of the first tasks in our Python program was establishing a connection with the Arduino.

The program searched the computer's available serial ports for descriptions containing words such as USB, Arduino, or CH340.

If the program could not identify the correct port, the port could also be entered manually.

The Arduino and Python programs both used a baud rate of 9600. The baud rate determines the speed at which information is transmitted through serial communication.

Both programs needed to use the same baud rate so that the information could be transmitted and interpreted correctly.

Another important consideration was that the Arduino IDE and Python could not both use the same serial port at the same time. After uploading the Arduino program, the Arduino IDE needed to be closed before Python established its connection.

Otherwise, Python could encounter a resource-busy error because the serial port was already being used.

This helped me understand that communication between hardware and software involves more than simply connecting a USB cable. The programs also need to use compatible settings and have access to the same communication channel.
Receiving and organizing the measurements
Once Python established a connection with the Arduino, it waited for the Arduino to send the word start.

This word acted as a signal that the scanner was beginning its measurement process.

Python then read the incoming information one line at a time.

Each line contained the pan angle, tilt angle, and distance. The program separated these three values using the commas between them.

The program also included error handling in case a line did not contain the expected information. If Python received an incorrectly formatted line, it could skip that line instead of stopping the entire program.

Additionally, the program checked whether the distance was negative. A negative distance indicated that the Arduino had identified an invalid measurement.

These measurements were excluded from the point cloud because they did not represent a valid location in three-dimensional space.

I learned that organizing data is an important part of programming. The computer needs to distinguish between information that can be used and information that should be excluded.

Without these conditions, an invalid measurement could potentially appear in the visualization and make the resulting point cloud less accurate.
Converting angles and distance into three-dimensional coordinates
One of the most interesting parts of the project was understanding how the scanner converted physical measurements into three-dimensional coordinates.

The Arduino provided three values for each measurement: pan, tilt, and distance. However, the three-dimensional graph required X, Y, and Z coordinates.

To convert these measurements, we used trigonometry.

The equations used in our program were:
\[
x=d\cos(t)\cos(p)
\]
\[
y=d\cos(t)\sin(p)
\]
\[
z=d\sin(t)
\]
In these equations:
- \(d\) represents the distance from the sensor.
- \(p\) represents the horizontal pan angle.
- \(t\) represents the vertical tilt angle.
- \(x\), \(y\), and \(z\) represent the coordinates of the measured point.
The horizontal angle helped determine the direction of the point across the horizontal plane, while the vertical angle helped determine its height.

The distance measurement determined how far away the point was from the scanner.

Before performing these calculations, Python needed to convert the angles from degrees into radians. This was necessary because Python's sine and cosine functions use radians.

The program accomplished this using the radians() function.

This part of the project helped me understand how mathematical concepts can be applied to real-world engineering problems. Rather than using trigonometry only to solve a diagram on paper, we were using it to determine the locations of physical measurements in three-dimensional space.

It also helped me understand why the scanner needed to keep track of its motor movements. Without the angles, the distance measurement alone would not be enough to determine where a point belonged.

For example, two measurements could have the same distance but represent completely different locations because the sensor was pointing in different directions.

The combination of distance and angle allowed the program to distinguish between these locations.
Creating the three-dimensional point cloud
After calculating the X, Y, and Z coordinates, the Python program stored them in three separate lists.

Each new valid measurement added another set of coordinates to these lists.

The program then used Matplotlib to create a three-dimensional scatter plot. Each point on the graph represented a measurement collected by the scanner.

We labeled the three axes X, Y, and Z, with the measurements expressed in centimeters.

The program also used a color gradient based on the Z coordinate. This allowed points at different heights to appear in different colors, making the three-dimensional structure easier to distinguish.

Rather than redrawing the entire graph after every measurement, the program updated the visualization after every 20 valid points.

This was important because repeatedly updating the graph after every individual measurement could make the visualization process slower.

As the scanner continued collecting measurements, the graph gradually became more populated with points.

The Arduino eventually sent the word done, which signaled to Python that the scanning process was complete. Python then closed the serial connection and displayed the completed point cloud.

The final visualization allowed us to examine the information collected by the scanner in three-dimensional space.

[Insert a screenshot of the actual 3D point cloud here.]

Figure 4. The three-dimensional point cloud generated from the measurements collected by our scanner.
Complete Python Code
import serialimport serial.tools.list_portsimport matplotlib.pyplot as pltfrom math import radians, sin, cos# ===== HOW TO USE =====# 1. Install the libraries once:  pip3 install pyserial matplotlib# 2. Upload the scanner code to the Arduino, then QUIT the Arduino IDE#    (if it's open, Python can't connect: "Resource busy").# 3. Run:  python3 scanner3d_team.py## The script tries to find the Arduino's port on its own.# If it picks the wrong one, type your port between the quotes below.# Find it in the Arduino IDE under Tools -> Port.# Mac example: '/dev/cu.usbserial-130'   Windows example: 'COM3'port = ''baudrate = 9600   # must match Serial.begin() in the Arduino code# Auto-find the Arduino's port if none was typed inif port == '':    for p in serial.tools.list_ports.comports():        name = (p.device + ' ' + str(p.description)).lower()        if 'usb' in name or 'arduino' in name or 'ch340' in name:            port = p.device            breakif port == '':    print('!!! Could not find the Arduino. Plug it in, or type the port into the script. !!!')    exit()print('Using port:', port)ser = serial.Serial(port, baudrate, timeout=None)# Lists to store the 3D pointsx_coords = []y_coords = []
6. Connecting the Hardware and Software
One of the most important things I learned throughout this project was how the physical components of the scanner depended on the programming and how the programming depended on the physical components.

At first, I understood the motors, sensor, Arduino, and Python program as separate parts of the project. However, as I worked on the scanner, I began to understand that each component was part of a larger system.

The infrared sensor was responsible for collecting information about the object. However, the sensor could only measure in the direction it was facing.

The motors were responsible for changing that direction. However, the motors needed the Arduino to determine when and how far they should move.

The Arduino was responsible for coordinating the movement and collecting the measurements. However, the measurements still needed to be processed and visualized by Python.

Finally, Python was responsible for converting the information into coordinates and displaying the point cloud. However, the accuracy of the visualization depended on the information provided by the Arduino.

This relationship helped me understand the importance of systems engineering. A machine can contain several components that work correctly individually, but the overall machine may still fail if those components do not communicate properly.

For example, if the Arduino recorded an incorrect angle, Python could perform the mathematical calculations correctly but still place the point in the wrong location.

Similarly, if the sensor produced an inaccurate distance measurement, the final point cloud could contain a point that did not accurately represent the object's surface.

Understanding these relationships helped me approach the project as a complete system rather than simply a collection of electronic components.
7. Difficulties and Problem-Solving
Understanding unfamiliar programming concepts
One of my biggest challenges during this project was understanding the programming involved in the scanner.

Since I have limited experience with coding, many of the functions, variables, loops, and mathematical operations were unfamiliar to me.

At first, the length of the programs made them difficult to understand. There were several sections of code that appeared to be doing completely different things, and I needed to understand how they were connected.

To make the process more manageable, I divided the Arduino and Python programs into smaller sections.

For the Arduino program, I focused separately on the pin assignments, motor movement, distance calculations, scanning pattern, and serial communication.

For the Python program, I focused on establishing the connection, receiving the measurements, converting the data, and creating the visualization.

Breaking the programs into smaller sections helped me understand their overall structure. Instead of trying to memorize every line, I could focus on the purpose of each function and how it contributed to the final result.
Understanding the mathematical conversions
Another challenge was understanding how the scanner transformed electrical signals into three-dimensional coordinates.

There were several different types of information involved in this process. The sensor initially produced an analog electrical signal. The Arduino converted that signal into voltage and then used a formula to estimate distance.

The program also needed to determine the angle of the sensor based on the number of motor steps.

After receiving the distance and angle measurements, Python needed to convert them into X, Y, and Z coordinates.

Understanding why each conversion was necessary required me to connect mathematical concepts with the physical behavior of the scanner.

I learned that the computer cannot automatically understand what a physical measurement represents. The programmer needs to provide instructions that explain how the information should be interpreted.

This made me appreciate the amount of mathematical reasoning involved in creating technology that appears relatively simple from the outside.
Understanding the limitations of the scanner
Another important challenge was understanding that the scanner's measurements were estimates rather than perfect representations of reality.

The infrared sensor had a limited measuring range. If an object was too far away or the sensor did not receive a usable reflection, the measurement could be invalid.

The scanner also collected measurements at specific angular intervals rather than continuously measuring every possible point.

This meant that the scanner could potentially miss smaller details between measurements.

The number of rows and the horizontal spacing between measurements influenced how detailed the final point cloud could become.

I learned that engineering often involves balancing different priorities. Collecting more measurements could create a more detailed visualization, but it would also require more scanning time.

Similarly, increasing the speed of the motors could shorten the scanning process, but the scanner still needed enough time to settle before collecting measurements.

These considerations helped me understand that designing a machine involves making decisions about accuracy, efficiency, and practicality.
Communicating between the Arduino and Python
Another important part of the problem-solving process was understanding how the Arduino and Python communicated.

The Arduino needed to send the measurements in a consistent format, and Python needed to interpret that format correctly.

The program also needed to recognize when the scan started and ended.

Using the words start and done provided a simple way for the two programs to coordinate the scanning process.

The Python program also included conditions for skipping incorrectly formatted information and invalid distance measurements.

Through examining these sections of the code, I learned that programming is not only about telling a computer what to do when everything works correctly. It also involves considering what should happen when the computer receives unexpected information.

Including these conditions made the program more reliable because it could continue processing valid measurements without treating every incoming line as correct.
8. AI Use and Learning Resources
Since I have limited experience with programming, I used Claude AI as a resource to help develop and understand the code for our scanner.

I used AI because the project required programming concepts that were more advanced than the ones I was already familiar with. I needed assistance translating the physical goals of the scanner into instructions that the Arduino and Python could follow.

One of the main ways I used Claude was to help develop the Arduino program. I needed the program to control two motors, collect distance measurements from the infrared sensor, and send the information to the computer.

I also used AI to help develop the Python program that received the measurements and converted them into a three-dimensional visualization.

The areas in which AI assisted included:
- Developing the Arduino motor-control functions.
- Organizing the horizontal and vertical scanning pattern.
- Converting analog sensor readings into estimated distances.
- Establishing serial communication between the Arduino and Python.
- Processing the pan, tilt, and distance measurements.
- Converting the measurements into three-dimensional coordinates.
- Creating the point cloud using Matplotlib.
- Understanding the purpose of different functions and variables.
One important part of using AI was understanding how the generated code related to the physical scanner.

For example, the program included variables that controlled the number of motor steps, the number of scanning rows, and the amount of time the scanner waited before collecting a measurement.

Understanding these variables was important because changing them could affect the physical behavior of the machine.

If the number of steps between measurements decreased, the scanner would collect measurements at smaller angular intervals. If the number of rows increased, the scanner could cover a larger vertical range or collect more closely spaced measurements, depending on the other settings.

Similarly, changing the motor delay could affect the speed at which the scanner moved.

AI helped me access programming concepts that I would have otherwise found difficult to understand independently. However, I also learned that receiving code from an AI tool is not the same as fully understanding how the code works.

The physical components still needed to be assembled correctly, and the program needed to correspond to the actual arrangement of the motors and sensor.

The project required me to understand the relationship between the instructions in the program and the actions performed by the scanner.

For example, a line of code that moved the tilt motor downward was directly connected to the physical movement of the sensor. A mathematical equation in Python was directly connected to the location of a point on the graph.

Recognizing these connections helped me understand the purpose of the code beyond simply copying it into the Arduino IDE or Python.
Technical resources
The following resources provide additional information about the programming tools and concepts used in our project.

Arduino Documentation

https://docs.arduino.cc/

This resource provides information about Arduino hardware, programming, and the different functions available for controlling electronic components.

Arduino Language Reference

https://docs.arduino.cc/language-reference/

This resource explains programming functions such as analogRead(), digitalWrite(), pinMode(), and serial communication.

PySerial Documentation

https://pyserial.readthedocs.io/en/latest/

This resource provides information about establishing serial connections and receiving information from devices such as the Arduino.

Matplotlib Documentation

https://matplotlib.org/stable/

This resource explains how Python can be used to create graphs, including three-dimensional scatter plots.

Python Mathematics Module

https://docs.python.org/3/library/math.html

This resource provides information about mathematical functions such as sine, cosine, and converting degrees into radians.

Claude AI

https://claude.ai/

Claude assisted with developing and understanding the programming used for the scanner.
9. Groupwork and Classroom Community
Working with Dylan and Matthew
My group consisted of Dylan, Matthew, and me. Throughout the project, we worked together to construct the physical scanner and complete the different stages of the project.

Dylan and Matthew helped with building the scanner. I also contributed to the construction process and worked with Mr. Raus to laser cut the pieces needed for the scanner's structure.

The project required collaboration because there were several different components that needed to come together before the scanner could function.

The physical structure needed to support the motors and sensor. The electronic components needed to communicate with the Arduino. The Arduino needed to collect and transmit measurements, and Python needed to process those measurements.

Even though these were different tasks, they were all connected to the same final objective.

One thing I learned about groupwork is that completing a project does not necessarily mean that every group member needs to have the same strengths.

Some aspects of the project required more experience with physical construction, while other aspects required an understanding of programming and mathematics.

Since I have limited programming experience, working on this project gave me an opportunity to develop skills outside of my usual strengths.

I also learned that collaboration involves understanding how individual contributions affect the progress of the entire group.

For example, the laser-cut pieces were necessary for constructing the physical scanner. Without the structure, the motors and sensor could not be positioned properly.

Similarly, the physical construction needed to be compatible with the programmed movements of the motors.

This helped me recognize that even when group members are working on different parts of a project, their work needs to connect.
My individual contributions
One of my main contributions was working with Mr. Raus to laser cut the pieces for the scanner.

This involved participating in the process of transforming our design into physical components that could be assembled.

I also contributed to building the scanner with Dylan and Matthew.

Another part of my contribution involved using Claude to assist with the programming and developing my understanding of the Arduino and Python programs.

I wanted to understand how the scanner collected measurements and how those measurements became a three-dimensional visualization.

Through documenting the project, I also had to explain the purpose of the different components and programming functions in a way that someone with similar experience could understand.

This encouraged me to think more carefully about what I had learned throughout the project.
Contributing to the classroom community
While working with Mr. Raus to laser cut our scanner pieces, I also helped collect laser-cut pieces for other groups.

Although this was a relatively small contribution, it gave me an opportunity to support other students in the classroom.

The classroom contained several groups working on different projects, and many of us needed access to the same equipment and resources.

Helping other groups collect their materials allowed me to contribute to the overall progress of the classroom rather than focusing exclusively on my own project.

I also received support from Mr. Raus during the laser-cutting process. Working with him helped me better understand how to use the available equipment to produce the components we needed.

This experience reminded me that asking for assistance is an important part of learning. Engineering projects often involve tools and concepts that students have not encountered before, and receiving guidance can help us develop the skills necessary to work more independently in the future.
What I learned about collaboration
Throughout the project, I learned that successful collaboration requires more than simply dividing up tasks.

It also requires group members to understand the shared objective and recognize how their individual work contributes to it.

For our scanner, the physical structure, electronics, and programming all needed to be compatible with one another.

Working with Dylan and Matthew helped me appreciate the importance of contributing to a shared project and taking responsibility for the parts of the process that I could help complete.

It also taught me that a group project can be an opportunity to learn from other people's experiences and approaches to problem-solving.
10. Final Results
By the end of the project, our group successfully created a functioning 3D infrared scanner.

The completed scanner was able to move horizontally and vertically, collect distance measurements, communicate with the computer, and generate a three-dimensional point cloud.

The physical scanner used two stepper motors to control the direction of the infrared sensor. The Arduino coordinated the movement of the motors and collected the sensor's measurements.

The Arduino then transmitted the angle and distance information to Python, which converted the measurements into X, Y, and Z coordinates.

The final point cloud demonstrated how individual measurements could be combined to create a three-dimensional representation of the information collected by the scanner.

One important distinction I learned was that a point cloud is not the same as a complete solid 3D model.

A point cloud consists of individual measurements positioned in space. It does not automatically connect those measurements into continuous surfaces.

However, the point cloud was still a successful result because it demonstrated that our scanner could collect physical measurements and translate them into a digital representation.

The final result also demonstrated the relationship between mechanical movement, electronic signals, programming, and mathematics.

Each component contributed to the scanning process, and the completed scanner would not have functioned without all of these components working together.
Possible future improvements
If I were to continue working on this project, one improvement I would consider would be increasing the number of measurements collected during each scan.

Our current program collected measurements every four motor steps and used six vertical rows.

By collecting measurements at smaller angular intervals, we could potentially create a denser point cloud with more detail.

However, this improvement would also increase the amount of time required to complete a scan.

I would need to consider the balance between the quality of the visualization and the efficiency of the scanning process.

Another improvement would be to investigate the accuracy of the infrared sensor by comparing its estimated distance measurements with known physical distances.

This would allow us to evaluate how accurately the mathematical conversion formula represented the sensor's actual measurements.

I would also be interested in exploring how a point cloud could be converted into a more continuous three-dimensional surface.

This could help transform the individual measurement points into a more recognizable digital model.

These possible improvements helped me understand that completing a functioning prototype does not necessarily mean that the engineering process is finished. A working prototype can provide the foundation for further experimentation and refinement.
11. Final Reflection
Overall, this project taught me a great deal about the relationship between engineering, mathematics, electronics, and computer programming.

Before beginning this project, I had limited experience constructing a machine that could collect physical information and transform it into a digital visualization.

I originally viewed a 3D scanner as a relatively complicated machine that would require a camera or some type of advanced imaging system.

Through this project, I learned that a scanner could create a three-dimensional representation by collecting individual distance measurements and using mathematical calculations to determine the location of each point.

One of the most important things I learned was that a successful engineering project requires several different systems to work together.

The infrared sensor could collect distance information, but it needed the motors to change its direction. The motors could move, but they needed the Arduino to control their movement. The Arduino could collect and transmit measurements, but Python was necessary to organize and visualize the information.

Understanding these relationships helped me develop a more complete understanding of how technology works.

I also learned that programming is not simply about writing lines of code. It involves understanding a problem, dividing it into smaller tasks, and developing a logical sequence of instructions that a computer can follow.

Since I do not have much coding experience, I initially found the programming aspect of the project challenging. However, breaking the code into smaller sections helped me understand the purpose of each function.

Using Claude also allowed me to explore programming concepts that I would have struggled to develop independently.

At the same time, I learned that AI-generated code still requires human understanding. The code needs to match the physical components, and the person using it needs to understand what the program is attempting to accomplish.

Another important lesson was the connection between mathematics and real-world applications.

The trigonometric equations used in Python allowed us to convert the scanner's angle and distance measurements into three-dimensional coordinates.

This helped me recognize that mathematical concepts can be used to solve practical engineering problems. The equations were not simply calculations that existed within the program; they directly determined where the measured points appeared in the visualization.

Working with Dylan and Matthew also helped me develop my collaboration skills.

Building the scanner required us to contribute to a shared objective and understand how the different parts of the project connected.

My experience working with Mr. Raus during the laser-cutting process also helped me become more familiar with the process of turning a digital design into physical components.

Additionally, helping collect laser-cut pieces for other groups gave me an opportunity to contribute to the classroom community.

One thing I would like to improve in future projects is my ability to understand programming more independently.

I would like to become more comfortable with functions, loops, variables, and mathematical operations so that I can eventually develop more of my own code rather than relying as heavily on AI assistance.

I would also like to learn more about sensor calibration and how engineers evaluate the accuracy of the measurements collected by their machines.

If I were to repeat this project, I would spend more time examining the relationship between the scanner's physical movement and the coordinates generated by the program.

I would also investigate how changing the scanning settings affects the density, accuracy, and completion time of the point cloud.

The most rewarding part of this project was seeing the physical scanner and the computer visualization work together.

It was satisfying to see how individual electronic components, laser-cut pieces, mathematical equations, and programming instructions could be combined into a functioning machine.

This project gave me a greater appreciation for the amount of work involved in developing technology. A device may appear to perform one simple task, but that task often depends on several different systems operating in a carefully organized sequence.

By the end of the project, I had developed a better understanding of how physical hardware, computer software, and mathematics can work together to solve a real-world problem.

I also gained experience collaborating with my group, using available classroom resources, and learning unfamiliar technical concepts.

Although the scanner could still be improved, I am proud that our group successfully created a functioning prototype that could collect physical measurements and transform them into a three-dimensional digital representation.
