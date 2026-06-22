class Vehicle:
    def start(self):
        print("Vehicle has started.")

class Bike(Vehicle):
    def ride(self):
        print("The bike is now being ridden.")

v1 = Vehicle()
v1.start()

v2 = Bike()
v2.start()
v2.ride()
