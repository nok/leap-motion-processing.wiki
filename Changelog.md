2015.04.06 - v2.2.4.1
- Added support for SDK 2.2.4+26750
	- Updated libraries

2015.03.01 - [**v2.2.3.1**](https://github.com/nok/leap-motion-processing/releases/tag/v2.2.3.1)
- Added support for SDK 2.2.3+25971
	- Updated libraries

2015.01.05 - [**v2.2.2.1**](https://github.com/nok/leap-motion-processing/releases/tag/v2.2.1.1)

- Added support for SDK 2.2.2+24469
	- Updated libraries

### v2.2.1.1

- Added support for SDK 2.2.1+24116
	- Updated libraries
- Changed public methods:
	- Class ```LeapMotion```
		- ```ArrayList<Finger> getOutstretchedFingers()```
	- Class ```Hand```
		- ```ArrayList<Finger> getOutstretchedFingers()```
- Added public methods:
	- Class ```LeapMotion```
		- ```ArrayList<Finger> getOutstretchedFingersByAngle()```
		- ```ArrayList<Finger> getOutstretchedFingersByAngle(int similarity)``` [0-100]
	- Class ```Hand```
		- ```ArrayList<Finger> getOutstretchedFingersByAngle()```
		- ```ArrayList<Finger> getOutstretchedFingersByAngle(int similarity)``` [0-100]

Fixed [getOutstretchedFingers() bug](https://twitter.com/harveymoon0/status/546479022687809537) 

### v2.2.1

- Fixed [getType() bug](https://twitter.com/Atlas_Slouched/status/537676868129140736) of fingers in gestures.

### v2.2.0

- Added support for SDK 2.2.0+23475
	- Updated libraries

### v2.1.6

- Added support for SDK 2.1.6+23110
	- Updated libraries
	- Improved [policy handling](https://community.leapmotion.com/t/policyflags-in-java/1941)
- Added public methods:
	- Class ```LeapMotion```
		- ```LeapMotion withBackgroundFrames()```
		- ```LeapMotion withoutBackgroundFrames()```
		- ```LeapMotion withCameraImages()```
		- ```LeapMotion withoutCameraImages()```
		- ```LeapMotion withOptimizedHdm()```
		- ```LeapMotion withoutOptimizedHdm()```
		- ```void printPolicyFlags()```
- Added public methods:
	- Class ```LeapMotion```
		- ```LeapMotion allowRunInBackground()```
- Cleaned up.

### v2.1.5.1

- Added *Image API*
- Added new class:
	- Class ```Image```
- Added public methods:
	- Class ```LeapMotion```
		- ```LeapMotion withCameraImages()```
		- ```boolean hasImages()```
		- ```ArrayList<Image> getImages()```
		- ```LeapMotion withOptimizedHdm()```
	- Class ```Image```
		- ```boolean isValid()```
		- ```int getId()```
		- ```int getWidth()```
		- ```int getHeight()```
		- ```boolean isLeft()```
		- ```boolean isRight()```
- Added new example [e3_camera_images.pde](examples/e3_camera_images/e3_camera_images.pde), which demonstrates the use of the *Image API*

### v2.1.5

- Added support for SDK 2.1.5+22699
	- Updated libraries
- Added public methods:
	- Class ```Arm```
		- ```PVector getPosition()```
		- ```PVector getRawPosition()```
	- Class ```LeapMotion```
		- ```LeapMotion allowRunInBackground()``` ← ```LeapMotion runInBackground()```
- Added public methods:
	- Class ```LeapMotion```
		- Added deprecation message to ```LeapMotion runInBackground()```

### v2.0.5 BETA

- Added support for SDK 2.0.5+18024 BETA
	- Updated libraries

### v2.0.4.1 BETA

- Added public methods:
	- Class ```LeapMotion```
		- ```ArrayList<Finger> getOutstrechtedFingers()``` (Default: 75%)*
		- ```ArrayList<Finger> getOutstrechtedFingers(int similarity)```*
	- Class ```Hand```
		- ```ArrayList<Finger> getOutstrechtedFingers()``` (Default: 75%)*
		- ```ArrayList<Finger> getOutstrechtedFingers(int similarity)```*

"*" = custom

### v2.0.4 BETA

- Added support for SDK 2.0.4+17546 BETA
	- Updated libraries

### v2.0.3.1 BETA

- Added public methods:
	- Class ```Gesture```
		- ```int getType()``` (-1=NO_GESTURE, 0=TYPE_CIRCLE, 1=TYPE_KEY_TAP, 2=TYPE_SCREEN_TAP, 3=TYPE_SWIPE)
	- Class ```CircleGesture```
		- ```int getDirection()``` (0=anticlockwise/left, 1=clockwise/right)

### v2.0.3 BETA

- Added support for SDK 2.0.3+17004 BETA
	- Updated libraries
- Added new class:
	- Class ```Arm```
- Added public methods:
	- Class ```Arm```
		- ```boolean isValid()```
		- ```PVector getWristPosition()```
		- ```PVector getWristRawPosition()```
		- ```PVector getElbowPosition()```
		- ```PVector getElbowRawPosition()```
		- ```float getWidth()```
	- Class ```Hand```
		- ```Arm getArm()```
		- ```boolean hasArm()```
	- Class ```LeapMotion```
		- ```LeapMotion moveWorld(Integer x, Integer y, Integer z)```
		- ```LeapMotion moveWorld(PVector origin)```

### v2.0.2.2 BETA

- Added public methods:
	- Class ```Hand```
		- ```boolean isValid()```
	- Class ```Bone```
		- ```boolean isValid()```
	- Class ```Finger```
		- ```boolean isValid()```
	- Class ```Tool```
		- ```boolean isValid()```
- Changed public methods:
	- Class ```LeapMotion```
		- ```Hand getHand(Integer id)```
		- ```ArrayList<Hand> getHands()```
		- ```Hand getFrontHand()```
		- ```Hand getLeftHand()```
		- ```Hand getRightHand()```
		- ```Finger getFinger(Integer id)```
		- ```ArrayList<Finger> getFingers()```
		- ```Tool getTool(Integer id)```
		- ```ArrayList<Tool> getTools()```

### v2.0.2 BETA

- Added support for SDK 2.0.2+16391 BETA
	- Updated libraries

### v2.0.1 BETA

- Added support for SDK v2.0.1+15831 BETA
	- Updated libraries
	- Added new Bone API
- Added new class:
	- Class ```Bone```
- Added public methods:
	- Class ```Bone```
		- ```float getLength()```
		- ```float getWidth()```
		- ```PVector getNextJoint()``` and ```PVector getRawNextJoint()```
		- ```PVector getPrevJoint()``` and ```PVector getRawPrevJoint()```
		- ```int getType()``` ([0-3], 0=distal, 1=intermediate, 2=proximal, 3=metacarpal)
		- ```PVector getDirection()``` and ```PVector getRawDirection()```
		- ```void draw()``` and ```void draw(boolean pre)```
	- Class ```Hand```
		- ```float getWidth()```
	- Class ```Finger```
		- ```Bone getBone(int index)``` ([0-3], 0=distal, 1=intermediate, 2=proximal, 3=metacarpal)
		- ```Bone getBone(int name)``` ("distal", "intermediate", "proximal", "metacarpal")
		- ```Bone getDistalBone()```
		- ```Bone getIntermediateBone()```
		- ```Bone getMetacarpalBone()```
		- ```Bone getProximalBone()```
		- ```void drawBones()``` and ```void drawBones(boolean pre)```
	- Class ```LeapMotion```
		- ```long getId()```
		- ```long getTimestamp()```
- Changed public methods:
	- Class ```Finger```
		- ```void draw()```
		- ```void draw(int radius)```
		- ```void draw(boolean pre)```
		- ```void draw(int radius, boolean pre)```
		- ```void drawJoints()```
		- ```void drawJoints(boolean pre)```
		- ```void drawLines()```
		- ```void drawLines(int radius)```
		- ```void drawLines(boolean pre)```
		- ```void drawLines(int radius, boolean pre)```
	- Class ```Hand```
		- ```void draw()```
		- ```void draw(int radius)```
		- ```void draw(boolean pre)```
		- ```void draw(int radius, boolean pre)```
		- ```void drawSphere()```
		- ```void drawSphere(boolean pre)```
		- ```void drawFingers()```
		- ```void drawFingers(int radius)```
		- ```void drawFingers(boolean pre)```
		- ```void drawFingers(int radius, boolean pre)```
- Fixed [Gestures in Processing](https://community.leapmotion.com/t/gestures-in-processing/873/11)

### v2.0.0 BETA

- Added support for SDK v2.0.0+13819 BETA
- Added public methods:
	- Class ```Hand```
		- ```Finger getFinger(int index)``` ([0-4], 0=thumb, 1=index, 2=middle, 3=ring, 4=pinky)
		- ```Finger getFinger(String name)``` ("thumb", "index", "middle", "ring", "pinky")
		- ```Finger getThumb()```
		- ```Finger getIndexFinger()```
		- ```Finger getMiddleFinger()```
		- ```Finger getRingFinger()```
		- ```Finger getPinkyFinger()```
		- ```float getConfidence()```
		- ```boolean isLeft()```
		- ```boolean isRight()```
		- ```float getGrabStrength()``` ([0..1])
		- ```float getPinchStrength()``` ([0..1])
		- ```void drawSphere()```
		- ```void drawFingers()```
	- Class ```Finger```
		- ```PVector getPositionOfJointTip()``` and ```PVector getRawPositionOfJointTip()```
		- ```PVector getPositionOfJointMcp()``` and ```PVector getRawPositionOfJointMcp()```
		- ```PVector getPositionOfJointPip()``` and ```PVector getRawPositionOfJointPip()```
		- ```PVector getPositionOfJointDip()``` and ```PVector getRawPositionOfJointDip()```
		- ```int getType()``` ([0-4], 0=thumb, 1=index, 2=middle, 3=ring, 4=pinky)
		- ```void drawLines()```
		- ```void drawJoints()```
	- Class ```Tool```
		- ```PVector getTipPosition()```
		- ```void draw()```
- Changed public methods:
	- Class ```Hand```
		- ```void draw()```
	- Class ```Finger```
		- ```void draw()```
	- Class ```Tool```
		- ```void draw()```
- Removed public methods:
	- Class ```Finger```
		- ```void drawDirection()```