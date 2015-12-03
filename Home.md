Pjsip has been compiled from sources for GNU/Linux 2.6.38-8-generic i686 , Ubuntu 11.04 distribution.
It has been compiled with ffmpeg-dev libraries enabled, SDL 2.0 framework and video4linux2(v4l2) library.  
In order to run the agent, you must navigate to the executable directory of pjsip, that is pjsip-apps/bin.  
So in order to run two clients and test their functionality, you run the commands:  
./pjsua-i686-pc-linux-gnu --config-file alice.cfg    
./pjsua-i686-pc-linux-gnu --config-file bob.cfg     

The cfg files hold some configurations for registering to the IMS network based on OpenIMSCore.  
Of course, the ip address and domain name must be changed to the values according to you network either local or public.

Enjoy.


