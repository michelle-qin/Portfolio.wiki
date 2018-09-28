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