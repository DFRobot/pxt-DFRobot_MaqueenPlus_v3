# Maqueen Plus V3

## Introduction

MakeCode extension for Maqueen Plus V3, a programming robot for STEAM education. It provides motor, LED, line sensor, ultrasonic and RGB blocks, plus intelligent line following, PID motion control, light sensor and RGB car light blocks.

## Basic usage

* Forward

```blocks
maqueenPlusV3.I2CInit()
maqueenPlusV3.controlMotor(maqueenPlusV3.MyEnumMotor.AllMotor, maqueenPlusV3.MyEnumDir.Forward, 100)
```

* Ultrasonic

```blocks
maqueenPlusV3.I2CInit()
basic.forever(function () {
    basic.showNumber(maqueenPlusV3.readUltrasonic(DigitalPin.P13, DigitalPin.P14))
})
```

* RGB LEDs

```blocks
maqueenPlusV3.I2CInit()
basic.forever(function () {
    maqueenPlusV3.setIndexColor(DigitalPin.P15, maqueenPlusV3.ledRange(0, 3), maqueenPlusV3.NeoPixelColors.Red)
    basic.pause(1000)
    maqueenPlusV3.setIndexColor(DigitalPin.P15, maqueenPlusV3.ledRange(0, 3), maqueenPlusV3.NeoPixelColors.Blue)
    basic.pause(1000)
})
```

* Line following

```blocks
maqueenPlusV3.I2CInit()
maqueenPlusV3.setIntersectionRunMode(maqueenPlusV3.Intersection.Straight)
maqueenPlusV3.patrolling(maqueenPlusV3.Patrolling.ON)
```

* PID motion control

```blocks
maqueenPlusV3.I2CInit()
maqueenPlusV3.pidControlDistance(maqueenPlusV3.SpeedDirection.SpeedCW, 50, maqueenPlusV3.MyInterruption.NotAllowed)
maqueenPlusV3.pidControlAngle(90, maqueenPlusV3.MyInterruption.NotAllowed)
```

* RGB car lights and light sensor

```blocks
maqueenPlusV3.I2CInit()
maqueenPlusV3.setRgblLed(maqueenPlusV3.DirectionType.All, maqueenPlusV3.CarLightColors.Green)
basic.forever(function () {
    basic.showNumber(maqueenPlusV3.readLightIntensity(maqueenPlusV3.DirectionType2.Left))
})
```

## License

MIT

Copyright (c) 2020, microbit/micropython Chinese community

## Supported targets

* for PXT/microbit


```package
maqueenPlusV3=github:DFRobot/pxt-DFRobot_MaqueenPlus_v3
```
