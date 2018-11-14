Working on making the beam turn off after 5 seconds AND having a user be able to turn it off anytime in between (i.e. user control overrides timer).

As for first part, I implemented a timer that worked for this purpose. See code below: 

`void timerIsr()`
`{`
    `Serial.println("[debug] timer");`
    
    `if (!(--tick_count))                             // Count to 2S`
    `{`
      `tick_count = TICK_COUNTS;                      // Reload`
      `tick_2s_isr();                                 // Call the 2S routine`
    `}`
    
    `if (!(--tick_count1))                             // Count to 2S`
    `{`
      `tick_count1 = TICK_COUNTS1;                      // Reload`
      `tick_3s_isr();                                 // Call the 2S routine`
    `}`
`}`

`void tick_2s_isr()`
`{`
  `Serial.println("[debug] timer 2s");`
  
  `if (in_long_isr)`
      `return;`

  `in_long_isr = true;`

  `volatile long i;`

  `interrupts();`

  `if (motorCount == false) {`
    `turnOffBeam();`
    `beamState = LOW;`
    `beamCount = false;`
  `}`

  `noInterrupts();`
  `in_long_isr = false;`
`}`

`void tick_3s_isr()`
`{`
  `Serial.println("[debug] timer 3s");`
  
  `if (in_long_isr)`
      `return;`

  `in_long_isr = true;`

  `volatile long i;`

  `interrupts();`

  `if (motorCount == true) {`
    `turnOffMotor();`
    `motorState = LOW;`
    `motorCount = false;`
  `}`

  `noInterrupts();`
  `in_long_isr = false;`
`}`

However, I noticed a problem with this code: it starts the timer irrelevant of the beam button. Say you want the beam to turn off at second 5. If you turn the beam on at second 4, it will only stay on for a second. We want the timer to be based off of the beam - i.e. timer initiated when beam is turned on.

To fix that, I worked with Wade to implement the code below:

`    if (beamState == HIGH)`
  `{`
    `startTime = millis();`
    `endTime = startTime + 5000;`
    `buttonPressed = true;`
    `while (millis() < endTime)`
    `{`

     `}`
       `turnOffBeam();`
        `beamState = LOW;`
        `beamCount = false;`
  `}`

That code works. Now, onto the second part of our goal - having the user control override the timer. This is a little bit trickier. Work in progress . . . 
Also noticed that the motor is kinda wonky now with the above implementation