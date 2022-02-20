Our installation sends the local buffpy package to a set of devices with SCP. The installer also creates a systemd service to run on start up.

The source code on each robot is the same. The difference is the configuration it is launched with. These configurations are defined in buffpy/config/lib. Ex:

    infantry.yaml
    hero.yaml
    sentry.yaml

These yaml files can each import their own program configurations. This means that the source is the same but the system running can be dramatically different.

Users can define what type of robot each device is using buffpy/config/robots/robot.yaml. This file links a device's hostname to a robot type. If the installer can find that device it will install the code and create a startup service.

To run the install make sure your target devices are registered in buffpy/config/robots/robot.yaml. Ex:

    edge0:
      - 'infantry'
    edge1:
      - 'hero'
    edge2:
      - 'sentry'

and if you haven't yet, run 

    buffpy --build debug

Using the buffpy CLI run the install with:

    buffpy --install
