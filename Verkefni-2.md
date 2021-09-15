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