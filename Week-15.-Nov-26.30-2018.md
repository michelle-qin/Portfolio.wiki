To clarify, the problem with the beam timer is this: **When a user interrupts the beam timer (i.e. while the beam is on, a user presses the button to turn the beam off), the timer does NOT restart. This leads to an error because the next time a user turns the light on, the timer will be inconsistent (i.e. timer is currently set to 10 seconds. When a user interrupts the beam timer, the timer is not reset to 10 and will change to a different value).**

The beam timer alone (i.e. without any user interruption whatsoever) works. When the beam turns on, 10 seconds will pass and then it will turn off automatically. 

I worked with a mentor named Joe to figure this out today. We specifically looked at the method for the timer, pasted below:

void timerIsr()
{
  Serial.print("[debug] time ");
  Serial.println(i);

  i++;

  if (!(--tick_count))                             // Count to 10S
  {
    tick_count = TICK_COUNTS;                      // Reload
    tick_2s_isr();                                 // Call the 2s routine
  }

  if (!(--tick_count1))                             // Count to 30S
  {
    tick_count1 = TICK_COUNTS1;                      // Reload
    tick_3s_isr();                                 // Call the 3s routine
  }
}



When the beam light is turned on with method "TurnOnBeam()", it calls "Timer1.initialize(timerIsr)."

What we realized was the if loop 

Future Work:
-test trials
-commenting
-push to GitHub