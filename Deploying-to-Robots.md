Our installation sends the local buffpy package to a set of devices with SCP. 

The source code on each robot is the same. The difference is the configuration it is launched with. These configurations are defined in buffpy/config/lib. Ex:

    infantry.yaml
    hero.yaml
    sentry.yaml

These yaml files can each import their own program configurations. This means that the source is the same but the system running can be dramatically different.

Users can define what type of robot each device is using buffpy/config/robots/robot.yaml. This file links a device's hostname to a robot type. If the installer can find that device it will install the code and set the type in buffpy/config/robots/self.yaml. The robot is started by calling run with the self.yaml. Althugh, you can call run with other config files if necessary.

To run the install make sure your target devices are registered in buffpy/config/robots/robot.yaml. Ex:

    edge0:
      - 'infantry'
    edge1:
      - 'hero_debug'
    edge2:
      - 'sentry'

The type of robot needs to correspond to its system launch yaml. Meaning every type should have a type.yaml in buffpy/config/lib.

and if you haven't yet, run 

    buffpy --build debug

Using the buffpy CLI run the install with:

    buffpy --install
