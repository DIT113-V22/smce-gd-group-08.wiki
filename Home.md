## Welcome!

This repository investigates how to modify a RayCast Car to drive on a vertical plane. It is based on the SCME-Godot emulator software and adds a WorkCar class that can be extended and modified through modding. It also adds a WorkWheel gd script that tries to rethink the wheels physics to move on the vertical plane with a RayCast for collision detection.

[![Watch the video](https://user-images.githubusercontent.com/36161357/172402294-fb4500b1-e0df-44e1-ba14-f846ee674899.png)](https://photos.app.goo.gl/Dxy5Bc47y1zjBrNQ8)

As for now the RayCast still points downwards though it has been rotated and I am working out how to distinguish between global transformation vectors and Godot physics server transformation vectors which is most likely the root of the problem.

Even so, it looks like when a node inherits from RigidBody whether you custom write its physics or not, any collision shapes you apply confuse the physics server and make it snap back into default physics calculations.

Therefore, the solution to this is either 
* go for Area3d type of node and hardcode forces and collision response 
* make the car drive vertically fighting its own weight with increased motor impulse. (the car would be climbing a few meters tops)
 
As for now, the WorkCar drives up and down but no collision shapes are supported.
