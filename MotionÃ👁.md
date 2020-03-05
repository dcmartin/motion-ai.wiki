# Introdution
MotionÃ👁 (aka `motion`) is a solution for situational awareness from one or more cameras.  

## Components
There are two (2) primary components to this solution:

+ [Home Assistant](http://home-assistant.io) - Automation for heterogeneous IoT devices
+ [`motion`](http://github.com/dcmartin/hassio-addons/tree/master/motion/README.md) - Home Assistant _add-on_ for sending MQTT payloads from the [Motion Project](https://motion-project.github.io/) software

In addition, there are AI services that may be used to process the MQTT messages from `motion`:

+ [`yolo4motion`](http://github.com/dcmartin/open-horizon/tree/master/yolo4motion/README.md) - Process through [YOLO](https://pjreddie.com/darknet/yolo/) and publish MQTT results
+ [`alpr4motion`](http://github.com/dcmartin/open-horizon/tree/master/alpr4motion/README.md) - Process through [OpenALPR](http://github.com/dcmartin/openalpr) and publish MQTT results
+ [`face4motion`](http://github.com/dcmartin/open-horizon/tree/master/face4motion/README.md) - Process through [OpenFACE](http://github.com/dcmartin/openface) and publish MQTT results

## Configuration
Please refer to the [configuration](http://github.com/dcmartin/motion/tree/master/docs/MOTION.md)
