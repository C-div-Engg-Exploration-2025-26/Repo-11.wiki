# 7.1 MOTOR SIZING CALCULATIONS
Volume of moving component

Volume = 980027.87263 mm³
= 980.028 cm³

## Material Density

Assume PLA material density = 1.24 g/cm³

## Mass Calculation

Mass = Density × Volume

Mass = 1.24 × 980.028

Mass = 1215 gms

## Force Calculation

Coefficient of friction, μ = 0.5

Acceleration due to gravity, g = 9.81 m/s²

## Net Horizontal Force

F = μ × m × g

F = 0.5 × 1.215 × 9.81

F = 5.96 N

## Torque Calculation

Radius of drive shaft = 1 cm

## Torque Required

T = F × r

T = 5.96 × 0.01

T = 0.0596 N-m

Total Torque (Including F.O.S = 1.5)

T = 0.0596 × 1.5

T = 0.0894 N-m

Converting into kg-cm

T = 0.0894 × 10.197

T = 0.91 kg-cm

## Power Calculation

Assume motor speed = 60 rpm

Power,

P = (2πNT)/60

P = (2π × 60 × 0.0894)/60

P = 0.56 W

THEREFORE:-

THE MOTOR SELECTED IS NEMA-17 STEPPER MOTOR WHICH PRODUCES A TORQUE OF 0.5 N-m (5.1 kg-cm) AND HAS A CURRENT RATING OF 1.2 A.


# 7.2 ADAPTER CALCULATIONS
## Adapter Selection

Power Required = 0.00339 W

Supply Voltage = 12 V

Factor of Safety = 1.25

## Current Calculation

P = V × I

Load Current,

I = P/V

I = 0.00339/12

I = 0.0002825 A

## Current Including F.O.S

I = 1.25 × 0.0002825

I = 0.000353 A

THEREFORE:-

THE ADAPTER SELECTED IS 12V–2A DC ADAPTER.

Since the required current is only 0.000353 A and the selected adapter can supply up to 2 A, the adapter is capable of safely powering the prototype with sufficient margin.

FINAL SELECTION

Motor: NEMA-17 Stepper Motor (0.5 N-m Torque, 1.2 A)

Adapter: 12 V, 2 A DC Adapter.