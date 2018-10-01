Noticed an error in the Perpetual Motion machine code where the button wouldn't toggle the gate or staircase until the second button press. Worked with mentor Nikolai to figure it out last week by calling the toggle function twice - our theory is the first toggle function is being read too quickly that it's not registering. 

To make it more clear, instead of calling toggle twice, we made a new function that we could use instead. See updated code below. 

    def reliableSetPWM(port, PWM):
        RPiMIB.sendPWM(port, PWM)
        sleep(0.05) 
        RPiMIB.sendPWM(port, PWM)

It is implemented as follows:

    def openGate(self, isOpen):
        if (isOpen == False):
            self.ids.gate.text = "Open Gate"
            reliableSetPWM(4, 500)
            #RPiMIB.sendPWM(4, 500)
            print('close gate')
        else:
            self.ids.gate.text = "Close Gate"
            print('open gate')
            reliableSetPWM(4, 4000)
        self.isGateOpen = isOpen

Another error we noticed is that the ramp turning on/off seemed to affect the other components. This might be due to interfering PWM signals. To account for this,  we simply changed the order of the initialize() method. See below.

    def initialize(self):
        self.isGateOpen = False
        self.isRampHome = HOME
        self.isStaircaseOn = False
        self.resubmitState()

Another function Nikolai and I created is resubmitState() which is supposed to account for the same thing as stated above (interference from ramp). 

    def resubmitState(self):
        if self.submitRamp:
            self.homeRamp(self.isRampHome)
            self.submitRamp = False
        self.turnOnStaircase(self.isStaircaseOn)
        self.openGate(self.isGateOpen)

New & Strange Error: the ramp was only going up 1/4 of the way when it should've been going to the top of the ramp. 
Retraced to see if any code was changed - didn't find anything.
When the ramp goes to the top, it moves the "rampLength" of 730. I replaced that value with 1500 and noticed the ramp went up further (around 1/2 up the ramp). I increased the value to 3000, but that caused the ramp to crash into the top. Tested different values and then ultimately went back to 730, which worked as desired.
Nikolai explained to me that the problem may have occurred because of inconsistency with the hardware (due to cheap material). He gave some wise advice for software engineers: sometimes, we just have to work around the hardware with the code. 

Expansion: I want to run the ramp and staircase simultaneously in the Start process. The error right now is interfering PWM signals, which causes the staircase to lag and run way more slowly than it should. I worked with Nikolai, who taught me some important concepts. Essentially, Kivy is sending a signal for the ramp to run, and then it blocks any other user-interface touch (such as, a touch to start the staircase) until the ramp is completely done running. We went into the Stepper.py file (where the ramp.home function is defined) to confirm this. See function below (particularly, the while loop, which acts to block any action until the readSwitch() == True, or when the ramp is finished running). 

    def home(self, direction):
        self.run(direction, self.speed)
        
        while self.readSwitch() == False:
            continue
            
        self.hardStop()
        self.setAsHome()

Nikolai and I decided to go about this by making a function that would use some parts of the Stepper functions, but would avoid the blocking part. This function would be written in the main.py file. Below is what we have, followed by explanations.

    screen = MainScreen(name = 'main')
    Clock.schedule_interval(screen.update, 1.0/30.0)
    sm.add_widget(screen)

    def update(self, timeElapsed):
		#pull ramp state
        print('update')
        if self.readSwitch():
            self.hardStop()
            self.setAsHome()

These functions act to add a timer that will check (or, update) the ramp status in equal intervals. This way, it will remove the blocking because instead of checking the status at the end, it checks the status throughout the process). Once the self.readSwitch() is true, the ramp will stop and the home will be set to the new position. 

Another thing I learned today: "self" is only defined in the class that it's in. If you're not in a class, there is no "self". In order to call a function from another class, you have to do "(object name).(method name)". If you're calling the method in the class, it is "(self).(method name)"

Note to self: Another thing I want to do is implement sensors for "perpetually" running process 