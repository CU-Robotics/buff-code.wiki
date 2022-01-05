# run

_Ubuntu or Docker_

As mentioned before in buff.bash we add a directory to our PATH. This directory is buff-code/buffpy/bin. The relevance of this is that we now have the ability to call our python tools from the terminal. You'll notice a buffpy and a run script (possibly some teensy stuff as well), these are python scripts that do two different things. This section will talk about run, check out building to learn more about buffpy.

run is meant to be called from a terminal with either a python script name, or a yaml file. The usage looks like:

    run mds_pipeline.yaml

or

    run cv_stream_test.py

The point of this script is to save application configurations and make them easily editable. This allows us to integrate new systems without changing the old ones. It also allows us to switch a configuration to debug mode. The yaml files are structured as so:

    DEBUG:
      'False'
  
    TOPICS:
      RAW_IMG:
        'image_raw'
      BOUNDARY:
        'detected_boundary'
      TARGET:
        'detected_targets'

    PACKAGE:
      'buffpy'

    NODES:
      CAMERA:
        FILE:
          'visual_spawner.py'
        TOPICS:
          - 'RAW_IMG'
        CONFIG:
          'default_camera.yaml'
      DETECTOR:
        FILE:
          'mds_detector.py'
        TOPICS:
          - 'RAW_IMG'
          - 'BOUNDARY'
        CONFIG:
          'mds_hsv_blue.yaml'
      TRACKER:
        FILE:
          'mds_tracker.py'
        TOPICS:
          - 'BOUNDARY'
          - 'TARGET'
      SERIAL:
        FILE:
          'serial_handler.py'
        TOPICS:
          - 'TARGET'

run will do three things: parse the input, launch programs and wait to kill the programs. run can be called with a python script or a yaml file, in either case this becomes the target. In the python case we can also pass arguments:

    run cv_stream_test.py debug 'some_configuration_file.yaml' 

run will save the arguments and pass them to our python script when it launches. run has two types of programs: a core and sub-processes. In the python launch the python file is our core and there is not any sub-processes. In a system launch roscore is the core and the sub-processes (nodes) are defined in the config yaml.

system launches ignore arguments other than a yaml file. The launcher instead will load the data from the config and then launch roscore and the defined sub-processes. An important thing to know is how run launches the nodes. run uses a roslaunch api, this is similar to using launch files but without the files, there is less overhead if we use yamls and run vs roslaunch files. The way we launch our nodes would be somewhat equivalent to:

    python3 cv_stream_test.py 'sys-launch' 'False' 'config.yaml' 'topic1' 'topic2' 'topic3' ...
            program            sys-launch   debug   config file   rostopics ...


 There is an example of how to handle this in MDS_Detector, it imports and uses a function from buffvision to dissect the args.