# Need statement:
To explore how robots mimic human/animal foot motion we need a octapod walking machine that can step forward, sense obstacles, and keep itself balanced using heel to toe contact.
|Sl.No|  Questions   |         Answer          |   Objective/Function/Constraint  |
|-----|--------------|-------------------------|----------------------------------|
| 1.|SHOULD THE MACHINE BE AUTOMATIC OR MANUAL OR SEMI-AUTOMTIC?|THE MACHINE SHOULD BE SEMI-AUTOMATC.| Objective |
| 2.|SHOULD THE MACHINE BE MOVABLE OR FIXED AT A PLACE?|THE MACHINE SHOULD BE MOVABLE| Objective  |
| 3.|WHAT IS THE REQUIREMENT OF THE MACHINE?|IMITATE HUMAN WALKING| Objective  |
| 4.|WILL THE MACHINE OPERATE SMOOTHLY ON UNEVEN SURFACES?| Yes | Objective   |
| 5.|SHOULD THE MACHINE BE ENERGY EFFICIENT?|YES, IT SHOULD BE ENERGY-EFFICIENT| Objective  |
| 6.|WILL THE MACHINE MOVE IN BOTH FORWARD AND BACKWARD DIRECTIONS?|THE MACHINE WILL MOVE IN BOTH FORWARD AND BACKWARD DIRECTIONS| Objective  |
| 7.|WHAT IS THE MAIN FUNCTION OF THE LEG MECHANISM?|TO LIFT UP THE LEGS AND PLACE IT DOWN WHEN IN MOTION| Function |
| 8.|HOW DOES THE CONTROL SYSTEM SUPPORT THE MACHINE?|TO MAINTAIN BALANCE AND STABILITY WHILE WALKING| Function   |
| 9.|HOW MOTION  IS ACHIEVED IN THIS WALKING MACHINE?|BY CHANGING SPEED AND DIRECTION WHEN REQUIRED| Function  |
| 10.|WHAT KIND OF MOTION PATTERN WILL THE MACHINE FOLLOW?|THE MACHINE WILL FOLLOW STRAIGHT LINE MOTION| Function  |
|11.|HOW WILL THE MACHINE ENSURE SAFETY CONTROL WHILE WALKING?|BY AVOIDING COLLISIONS/OBSTACLES| Function |
|12.|HOW WILL WALKING MACHINE DETECT AND AVOID OBSTACLE'S ?|BY USING SENSORS| Function |
|13.|HOW WILL THE MACHINE RESPOND TO OBSTACLES?|BY USING LED AND BUZZER| Function  |
|14.|WHAT IS THE MAXIMUM WEIGHT AND SIZE ALLOWED FOR THE MACHINE?|WEIGHT WITHIN 2KG AND DIMENSION APPROX 1.5ft*1.5ft*1.5ft| Constraint  |
|15.|WHAT IS THE  MAXIMUM BUDGET FOR BULDING IT?|LESS THAN 5000|Constraint   |
|16.|WHAT  THE WALKING SPEED OF THE MACHINE?|0.2-0.5 m/s FOR STABILITY AND SAFETY| Constraint  |
|17.|WHAT ENVIRONMENTAL CONDITIONS MUST BE CONSIDERED?|THE MACHINE SHOULD OPERATE IN NORMALS CONDITIONS AVOIDING WATER OR EXTREME HEAT| Constraint  |
## 1.2 Basic Survey and requirements
|Sl.No| Observation from surveys |Requirements|
|-----|--------------------------|------------|
|1.| Weight of the Robot| The robot should be lightweight and portable for easy handling and movement| 
|2.| Walking Mechanism | The robot should achieve smooth and balanced eight-legged walking using synchronized servo motion|
|3.| Cost | The system should be developed within a minimum budget using easily available components| 
|4.| Materials Used | Materials must be lightweight, durable, and suitable for precise motion without adding extra load |
|5.| Stability and Control |The robot must maintain proper balance while walking and respond effectively to programmed commands|
## 1.3  Identifying Client's Objectives
|Sl.No| Objectives|
|-----|------------|
|1.|The robot should be semi-automatic, capable of performing walking motion through programmed control|
|2.|The robot should be portable and lightweight for easy transportation|
|3.|The robot should be stable while walking on different surfaces without losing balance|
|4.|The robot should be energy-efficient and operate effectively with a rechargeable power source|
|5.|The robot should be user-friendly, allowing simple control through wireless communication or pre-programmed commands|
### Problem definition version 1.1:
Design an ESP32-based semi-automatic walking machine capable of stable eight-leg locomotion. The robot should move efficiently on uneven surfaces, be lightweight, portable, and user-friendly, with precise motion control through servo motors.
## 1.4 Identify constraints
|Sl.No | Constraints|
|-- | --------------|
| 1. | The maximum weight of the machine should be within 2 kg, and its dimensions should be approximately 1.5 ft × 1.5 ft × 1.5 ft|
| 2.| The maximum budget for building the machine should be less than Rs. 5000|
| 3.| The walking speed of the machine should be 0.2–0.5 m/s to ensure stability and safety|
| 4.| The machine should operate under normal environmental conditions, avoiding water or extreme heat|
### Problem definition version 1.2:
Design an ESP32-based semi-automatic octapod walking robot capable of smooth and stable movement on different terrains. The robot should be portable, lightweight, and user-friendly. It must not exceed the volume of 3 cubic feet, have a budget below Rs. 5000, and should operate continuously for at least 2 hours.
## 1.5 Establish Functions
|Sl.No | Functions|
|--- | -----------|
|1. | The main function of the leg mechanism is to lift up the legs and place them down during motion|
|2. | The control system supports the machine by maintaining balance and stability while walking|
|3. | Motion in the walking machine is achieved by changing speed and direction as required|
|4. | The machine will follow a straight-line walking pattern for controlled movement|
|5. | The machine ensures safety while walking by avoiding collisions and obstacles|
|6. | The walking machine detects and avoids obstacles using sensors|
|7. | The machine responds to detected obstacles by activating LED and buzzer alerts|
### Problem definition version 1.3:
Design an ESP32-based semi-automatic octapod walking robot capable of maintaining balance and movement across uneven surfaces with precise gait control. The robot should be portable and user-friendly, have a volume not exceeding 3 cubic feet, and a budget under Rs. 5000. It should alert the user when the battery is low and automatically stop movement when an obstacle is detected in its path.

















