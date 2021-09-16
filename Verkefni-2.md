# Verkefni 2
## Hluti 1
### Remote controle
* Hvað takkarnir gera: [Hér](https://github.com/Hakongard/Robotic_1/blob/main/Takkar.md)
* [Video](https://youtu.be/OHiGEUiVwYo)

```c++
#pragma config(Sensor, dgtl12, button,         sensorTouch)
#pragma config(Motor,  port10,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port1,           leftMotor,     tmotorNormal, openLoop)
#pragma config(Motor,  port6,           clawMotor,     tmotorVex269, openLoop, reversed)
#pragma config(Motor,  port7,           armMotor,      tmotorVex369, openLoop, reversed)
#pragma config(Sensor, dgtl12, button,         sensorTouch)

 // Þetta task lætur ef annað hvort neyðarhnappurinn á vélmeninu eða hnappurninn á fjarsteringunni þá stoppar allt
task emergancyButton()
{
	while(1 == 1){
		if( SensorValue[button] == 1 || vexRT[Btn7U] == 1)
			{
				stopAllTasks();
			}
	}
}

task main()
{
	startTask(emergancyButton); // Starta taskið svo það sé hlustandi allan tíman

	while(1 == 1)
  {
    motor[leftMotor]  = (vexRT[Ch2] + vexRT[Ch1]);  // (y + x)/2
    motor[rightMotor] = (vexRT[Ch2] - vexRT[Ch1]);  // (y - x)/2

    if(vexRT[Btn5U] == 1)       	//If button 5U is pressed...
		{
			motor[armMotor] = -127;    	//...raise the arm.
		}
		else if(vexRT[Btn5D] == 1)  	//Else, if button 5D is pressed...
		{
			motor[armMotor] = 127;   	//...lower the arm.
		}
		else                      		//Else (neither button is pressed)...
		{
			motor[armMotor] = 0;      	//...stop the arm.
		}

// Open, close or do not more claw
		if(vexRT[Btn6U] == 1)       	//If Button 6U is pressed...
		{
			motor[clawMotor] = 127;  		//...close the gripper.
		}
		else if(vexRT[Btn6D] == 1)  	//Else, if button 6D is pressed...
		{
			motor[clawMotor] = -127; 		//...open the gripper.
		}
		else                      		//Else (neither button is pressed)...
		{
			motor[clawMotor] = 0;    		//...stop the gripper.
		}
  }
}
```
---

## Hluti 2
### Bæta við neyðarhnappa á vélmenni og fjarsteringu

* [Video](https://youtu.be/tdFCa3yz8Xw)
* Ég setti Btn7U sem neyðarhnappan á fjarsteringunni
 ![](https://github.com/Hakongard/Robotic_1/blob/main/v2b.drawio.png)
```c++
#pragma config(Sensor, dgtl1,  leftEncoder,    sensorQuadEncoder)
#pragma config(Sensor, dgtl3,  rightEncoder,   sensorQuadEncoder)
#pragma config(Motor,  port1,           leftMotor,     tmotorServoContinuousRotation, openLoop)
#pragma config(Motor,  port10,          rightMotor,    tmotorServoContinuousRotation, openLoop)

float BASEDEGREE = 2.8;
int BASELENGTH = 562;
int turnarrey[14] = {-1, 1, 1, -1, -1, 1, -1, -1 , 1, -1, -1 , 1, 1, -1}; // mínus einn er hægri en plús einn er vinstri

void turn(int degree, int rightOrLeft = 1){
	if( rightOrLeft > 0){
		while(abs(SensorValue[rightEncoder]) < degree * BASEDEGREE){
			motor[rightMotor] = 100;
			motor[leftMotor] = -91;
		}
	}
	else{
		while(abs(SensorValue[leftEncoder]) < degree * BASEDEGREE){
			motor[rightMotor] = -116;
			motor[leftMotor] = 100;
		}
	}
}

// Þetta fall stopar mótorana og resetar encoderana svo ég þurfi ekki að búa til tvö föll
void stopMotorsAndResetEncoders(int stopTime)
{
	motor[rightMotor] = 0;
	motor[leftMotor] = 0;
	wait1Msec(stopTime);
	SensorValue[rightEncoder] = 0;
	SensorValue[leftEncoder]  = 0;
}

void drive(int distance, int b_f = 1)
{
	while(abs(SensorValue[rightEncoder]) < distance)
	{
		if(abs(SensorValue[rightEncoder]) == abs(SensorValue[leftEncoder])) // If rightEncoder has counted the same amount as leftEncoder:
		{
			// Move Forward
			motor[rightMotor] = 120 * b_f;		    // Right Motor is run at power level 120
			motor[leftMotor]  = 120 * b_f;		    // Left Motor is run at power level 120
		}
		else if(abs(SensorValue[rightEncoder]) > abs(SensorValue[leftEncoder]))	// If rightEncoder has counted more encoder counts
		{
			// Turn slightly right
			motor[rightMotor] = 50 * b_f;		    // Right Motor is run at power level 50
			motor[leftMotor]  = 120 * b_f;		    // Left Motor is run at power level 120
		}
		else	// Only runs if leftEncoder has counted more encoder counts
		{
			// Turn slightly left
			motor[rightMotor] = 120 * b_f;		    // Right Motor is run at power level 120
			motor[leftMotor]  = 50 * b_f;		    // Left Motor is run at power level 50
		}
	}
}

task emergancyButton() // Bætti þessu við
{
	while(1 == 1){
		if( SensorValue[button] == 1 || vexRT[Btn7U] == 1)
			{
				stopAllTasks();
			}
	}
}

task main()
{
	startTask(emergancyButton); // Starta taskið svo það sé hlustandi allan tíman
	
  wait1Msec(1000);                  // Wait 2000 milliseconds before continuing

  for( int i = 0; i < 14; i++) // fer í gegnum 14 sinnum og ég nýti mer töluna til að fara í gegnum arreyið
  	{
  		stopMotorsAndResetEncoders(500);
  		drive(BASELENGTH);
  		stopMotorsAndResetEncoders(500);
  		turn(90,turnarrey[i]);

  	}
}
```
