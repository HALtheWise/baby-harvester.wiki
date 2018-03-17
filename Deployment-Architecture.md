# Resin deploy setup
The original deployment plan for this project utilized resin.io to deploy to raspberry pis. Resin makes it easy to deploy the same code to multiple devices at once. The deployment diagram for this is below.

![Imgur](https://i.imgur.com/oAE2EjB.png)

Ultimately, the Baby Harvester was demoed using a different architecture, but should you choose to use this one deployment instructions are below.
Resin.io has useful documentation for getting started with their system. Go to https://docs.resin.io/learn/getting-started/raspberrypi3/nodejs/ to review their documentation and set up your own device(s).
Be careful about testing that what you deploy to resin actually works. There is a log terminal for each device available from the resin dashboard, and those logs might be your only clue as to whether or not there were failures in a given build. Sometimes things will fail, but the container will still build, so unless you check the logs you may not know whether or not everything actually worked.

# Developing on a single device
If you want to develop on one device without deploying your code to all other devices, look into using resin's built-in local mode. Information on local mode and how to use it is at https://docs.resin.io/development/local-mode/.

# Deploying WPE to the screen
Code for deploying to the PiTFT screen came from https://github.com/resin-io-projects/resin-wpe.
Note: The base_image folder in the above linked repo is only useful for 1) examining what went into the base image, or 2) building your own image. It is *not* a necessary part of getting WPE to work via resin because the Dockerfile pulls from a Docker repo which holds the original base image.
We ran into issues trying to use this repo with a raspberry pi zero w. The resin-wpe repo is based on developing with a raspi3, which could be part of the problem, although the same Docker repo used for the base image also has another base image tagged as raspi-zero. When we switched over to using Python for our demo, we discovered that we were using some of the wrong GPIO pins to connect to the screen, and that ignoring the screen's touch capability made things easier. It is possible that had we had the same realization while developing a zero w, the screen would have worked. It is also possible that using that knowledge to test on a raspi3 would work. However nothing is certain without testing.

# Pivoting to Python
There has not been as much development for Rust as would have been useful for this project. Libraries were often unhelpful or non-existent, and there was ultimately not enough support for the functionality necessary here. There also were issues with deploying to resin, and these two things combined led us to pivot to getting something working in Python, rather than continuing to use Rust and resin. Our updated deployment diagram is shown below.

![Imgur](https://i.imgur.com/fXpalGX.png)