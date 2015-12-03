Running the Applications

Basic Peer-to-Peer
The easiest way to use pjsua is to use it in serverless configuration, to call or receive calls from 
other SIP user agents directly.
Running pjsua without any arguments will bind pjsua to TCP and UDP port 5060 of local host:
$ ./pjsua
This command below will initiate outgoing call to some SIP URL:
$ ./pjsua sip:192.168.0.10

Registering with SIP Provider
This command below will make pjsua send outgoing requests (such as INVITE) with  from:
header set to sip:alice@example.com, but pjsua  will not register to any SIP servers:
$ ./pjsua --id sip:alice@example.com

To make pjsua register to a SIP provider, the command below can be used. This will make pjsua 
register to sip: example.com  server using user-id alice and password secret. All command line 
arguments are mandatory:
$ ./pjsua --id sip:alice@example.com --registrar sip:example.com \
--realm  * --username alice --password secret

Config File
The config file basically are the same command line arguments, saved in a file! For example, to 
specify above command line in the file called alice.cfg:
# This is a comment in the config file.
--id sip:alice@example.com
--registrar sip:example.com
--realm *
--username alice
--password secret 
And to use the config file:
$ ./pjsua --config-file alice.cfg



In order to establish a connection between two clients, you must run the two user agents:
 ./pjproject/pjsip-apps/bin/pjsua-i686-pc-linux-gnu --config-file alice.cfg   on one client
 ./pjproject/pjsip-apps/bin/pjsua-i686-pc-linux-gnu --config-file bob.cfg   on another client 


