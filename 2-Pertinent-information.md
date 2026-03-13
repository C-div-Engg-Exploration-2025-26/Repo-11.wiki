<!DOCTYPE html>
<html>
<head>
<title>3D Scanner Components and Working</title>

<style>
body{
font-family: Arial, sans-serif;
background:#f4f6f8;
margin:40px;
}

h1{
text-align:center;
}

table{
width:100%;
border-collapse:collapse;
background:white;
}

th,td{
border:1px solid #444;
padding:10px;
vertical-align:top;
}

th{
background:#e3e7ec;
}

a{
color:blue;
text-decoration:none;
}

a:hover{
text-decoration:underline;
}

.section{
margin-bottom:40px;
}
</style>
</head>

<body>

<h1>3D Scanner System – Components and Working Principle</h1>

<div class="section">
<table>

<tr>
<th>ELECTRONICS</th>
<th>MECHANICAL</th>
<th>LINKS AND WORKING PRINCIPLE</th>
</tr>

<tr>
<td>
1. Arduino Uno <br>
2. IR Distance Sensor (Sharp IR Sensor) <br>
3. Stepper Motor <br>
4. Stepper Motor Driver <br>
5. MicroSD Card Module <br>
6. Power Supply <br>
7. Connecting Wires
</td>

<td>
1. Rotating Turntable Platform <br>
2. Frame / Structure <br>
3. Lead Screw Mechanism <br>
4. Linear Guide Rods / Rails <br>
5. Sensor Mount Holder <br>
6. Base Plate
</td>

<td>
<a href="https://youtu.be/diuOMDRtlMI?si=2jg9WugcuOUo6JiL" target="_blank">
Watch Video
</a>

<p>
<b>Working Principle:</b><br>
The object is placed on a rotating platform. An IR distance sensor measures the distance to the object surface at different angles. The collected distance data is used to generate a 3D model.
</p>

</td>
</tr>


<tr>

<td>
1. Arduino Uno <br>
2. USB Webcam / Camera <br>
3. Laser Line Module <br>
4. Stepper Motor <br>
5. Stepper Motor Driver <br>
6. Power Supply <br>
7. Connecting Wires
</td>

<td>
1. Rotating Turntable Platform <br>
2. Scanner Frame / Structure <br>
3. Camera Mount Holder <br>
4. Laser Mount Holder <br>
5. Base Plate <br>
6. Motor Coupling and Support
</td>

<td>

<a href="https://youtu.be/7IadwA-m5shU?si=Dq3J0dpKc6JSfs" target="_blank">
Watch Video
</a>

<p>
<b>Working Principle:</b><br>
A laser line is projected onto the object while a camera captures the deformation of the laser line. Using laser triangulation and platform rotation, the system calculates the 3D shape of the object.
</p>

</td>

</tr>


<tr>

<td>
1. Arduino Uno <br>
2. Stepper Motor <br>
3. Stepper Motor Driver <br>
4. DC Motor <br>
5. Servo Motor <br>
6. Ultrasonic Distance Sensor <br>
7. Infrared Distance Sensor <br>
8. Laser Diode Module
</td>

<td>
1. Bearings <br>
2. Turntable <br>
3. Frame Structure <br>
4. Mounting Brackets <br>
5. Gears <br>
6. Pulleys <br>
7. Fasteners <br>
8. Lead Screw <br>
9. Slider Mechanism <br>
10. Motor Coupling
</td>

<td>

<a href="https://youtu.be/R12I6T9w3E?si=2ad_hSt9opeEqGKm" target="_blank">
Watch Video
</a>

<p>
<b>Working Principle:</b><br>
An ultrasonic sensor sends sound waves to the object and measures the reflected echo to determine distance. As the object rotates, multiple measurements are collected to create a 3D model.
</p>

</td>

</tr>


<tr>

<td>
1. Arduino Uno <br>
2. HC-SR04 Ultrasonic Sensor <br>
3. Servo Motor <br>
4. Stepper Motor <br>
5. Stepper Motor Driver <br>
6. Power Supply <br>
7. Connecting Wires
</td>

<td>
1. Rotating Turntable Platform <br>
2. Frame / Structure <br>
3. Sensor Mount Holder <br>
4. Motor Mount <br>
5. Base Plate
</td>

<td>

<a href="https://youtu.be/R12I6T9w3E?si=2ad_hSt9opeEqGKm" target="_blank">
Watch Video
</a>

<p>
<b>Working Principle:</b><br>
An ultrasonic sensor measures distance using echo signals. While the platform rotates, distance readings from different angles are combined to form a 3D representation of the object.
</p>

</td>

</tr>


<tr>

<td>
1. Arduino Uno <br>
2. IR Distance Sensor <br>
3. Stepper Motor <br>
4. Stepper Motor Driver <br>
5. Power Supply <br>
6. Connecting Wires
</td>

<td>
1. Rotating Turntable Platform <br>
2. Scanner Frame / Structure <br>
3. Sensor Mount Holder <br>
4. Motor Mount <br>
5. Base Plate
</td>

<td>

<a href="https://youtu.be/rprSG3BBp9U?si=58SoBaZQqD0Wnrp" target="_blank">
Watch Video
</a>

<p>
<b>Working Principle:</b><br>
An IR sensor measures the distance to the object while the platform rotates. Distance data from multiple angles is combined to generate a 3D representation of the object.
</p>

</td>

</tr>

</table>
</div>

</body>
</html>