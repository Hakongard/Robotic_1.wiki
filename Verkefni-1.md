## Hluti 1
### Færsla framm og til baka 
* [Video](https://youtu.be/Ed12dyWVXcc)
![](https://github.com/Hakongard/Robotic_1/blob/main/suicide.png)
```c++
#pragma config(Motor,  port1,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port10,           leftMotor,     tmotorNormal, openLoop)

const int BASETIME = 1200;

/* Þetta fall lætur mótorana fara af stað. Ég þurfti að seta mismunandi kraft á þá til að fá sem nákvamæmustu keyrslu*/
void drive( int time, int f_b)
{
	motor[rightMotor] = 110 * f_b;
	motor[leftMotor] = 95 * f_b;
	wait1Msec(time);
}

void stopMotor(int stopTime) /* Fallið stoppar mótorana svo þeir haldi ekki bara áfram*/
{
	motor[rightMotor] = 0;
	motor[leftMotor] = 0;
	wait1Msec(stopTime);
}

task main()
{
	wait1Msec(2000);
	for( int i =1; i < 6; i++) /* loopan hætir þegar hun er búin að keyra fimm sinnum */ 
	{
		drive(BASETIME * i, 1); /* Kalla á föllin set einn til að fara áfram og mínus einn til að að fara aftur á bak*/
		stopMotor(500);
		drive(BASETIME * i, -1);
		stopMotor(500);
	}
	stopAllTasks(); /* Stopar allt þegar loopan er buin */
}
```

***


## Hluti 2
### Færsla framm og til baka með Encoder
* [Video](https://youtu.be/ovqrO6doy54)
* ![](https://github.com/Hakongard/Robotic_1/blob/main/Encoder.png)
```c++
#pragma config(Sensor, dgtl1,  rightEncoder,        sensorQuadEncoder)
#pragma config(Sensor, dgtl3,  leftEncoder,         sensorQuadEncoder)
#pragma config(Motor,  port10,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port1,           leftMotor,     tmotorNormal, openLoop)

int BASEDISTANCE = 562;

void drive(int distance, int b_f)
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
			motor[rightMotor] = 120 * b_f;		    // Right Motor is run at power level 80
			motor[leftMotor]  = 50 * b_f;		    // Left Motor is run at power level 60
		}
	}
}

void stopMotor(int stopTime)
{
	motor[rightMotor] = 0;
	motor[leftMotor] = 0;
	wait1Msec(stopTime);
}

void resetEncoder()
{
	SensorValue[rightEncoder] = 0;	  // Set the encoder so that it starts counting at 0
	SensorValue[leftEncoder]  = 0;	  // Set the encoder so that it starts counting at 0
}

task main()
{
	wait1Msec(2000);							// Robot waits for 2000 milliseconds before executing program

	resetEncoder();

	for( int i =1; i < 6; i++)
	{
		drive(BASEDISTANCE * i, 1);
		stopMotor(500);
		resetEncoder();
		drive(BASEDISTANCE * i, -1);
		stopMotor(500);
		resetEncoder();
	}


}
```
***

## Hluti 1
### Færsla framm og snúningar
* [Video](https://youtu.be/7RSFaYBU1KY)
* ![](https://github.com/Hakongard/Robotic_1/blob/main/v1c.png)
```c++
#pragma config(Sensor, dgtl1,  rightEncoder,        sensorQuadEncoder)
#pragma config(Sensor, dgtl3,  leftEncoder,         sensorQuadEncoder)
#pragma config(Motor,  port10,           rightMotor,    tmotorNormal, openLoop)
#pragma config(Motor,  port1,           leftMotor,     tmotorNormal, openLoop)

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

task main()
{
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