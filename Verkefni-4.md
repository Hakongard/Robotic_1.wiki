## LINE Sensorar
* ### [Video](https://youtu.be/UaNMa-SXtb4)
![](https://github.com/Hakongard/Robotic_1/blob/main/verkefni4.drawio.png)

```c++
#pragma config(Sensor, in3,    lineFollowerRIGHT,   sensorLineFollower)
#pragma config(Sensor, in4,    lineFollowerCENTER,  sensorLineFollower)
#pragma config(Sensor, in5,    lineFollowerLEFT,    sensorLineFollower)
#pragma config(Motor,  port10,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port1,           leftMotor,     tmotorNormal, openLoop)


int threshold = 505;

//+++++++++++++++++++++++++++++++++++++++++++++| MAIN |+++++++++++++++++++++++++++++++++++++++++++++++
task main()
{
	wait1Msec(1000);          // The program waits for 1000 milliseconds before continuing.

	while(1==1)
	{
		if(SensorValue(lineFollowerRIGHT) > threshold && SensorValue(lineFollowerCENTER) > threshold && SensorValue(lineFollowerLEFT) > threshold)
		{
			motor[leftMotor]  = 40;
			motor[rightMotor] = 40;
		}
		else
		{
			if(SensorValue(lineFollowerCENTER) > threshold)
			{
				// go straight
				motor[leftMotor]  = 50;
				motor[rightMotor] = 50;
			}
			// RIGHT sensor sees dark:
			else if(SensorValue(lineFollowerRIGHT) > threshold)
			{
				// counter-steer right:
				motor[leftMotor]  = 60;
				motor[rightMotor] = 0;
			}
			// CENTER sensor sees dark:
			// LEFT sensor sees dark:
			else if(SensorValue(lineFollowerLEFT) > threshold)
			{
				// counter-steer left:
				motor[leftMotor]  = 0;
				motor[rightMotor] = 60;
			}
		}
	}
}
//++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

```