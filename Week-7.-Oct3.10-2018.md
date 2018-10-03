**Implementing Sensors**

Currently working on implementing sensors so the "Start" process can start immediately when the ball comes back to home (thus, executing a "perpetual" motion). 

To implement sensors, I imported the following:
    
    import Slush
    SlushEngine = Slush.sBoard()

The new code was implemented as follows (work in progress):

    def auto(self):
        self.ids.auto.text = "Stop"
        self.ids.auto.color = 0.180, 0.188, 0.980, 1
            
        self.initialize()
        sleep(1)
            #if (SlushEngine.getIOState(j, i) == 
            #if (self.isBallAtBottomOfRamp()):
        self.homeRamp(TOP)
            
        self.homeRamp(HOME)
            
        self.turnOnStaircase(False)
            
        sleep(1)
            
        self.turnOnStaircase(True)
        sleep(5)
        self.openGate(True)
        sleep(1)
        self.openGate(CLOSE)
        self.turnOnStaircase(False)
        self.openGate(False)
            #self.ids.auto.text = "Start"
        if (SlushEngine.getIOState(0, 0) == False):
            self.numberOfCycles = self.numberOfCycles + 1
            if(self.numberOfCycles < 5):
                self.auto()
            self.ids.auto.text = "Start"