OpenRateSimple
==============
OpenRate Simple Example. The simplest non-trivial OpenRate application

*** Compatible with OpenRate 1.5.2.4 or later

Building
========

*** We might have to build and install the OpenRate core application before we
build this. Look at the Maven output and you will see something like this:

      [INFO] ------------------------------------------------------------------------
      [ERROR] BUILD ERROR<br>
      [INFO] ------------------------------------------------------------------------
      [INFO] Failed to resolve artifact
      
      Missing
      ----------
      1) OpenRate:OpenRate:jar:1.5.2.4<br>
      
*** If this is the case, clone the main OpenRate framework repository and clean and
install it.

Once you have the OpenRate dependency, you can build and install the application

mvn clean install

==========
### Running
==========

*** You should see the message that the framework is running.

*** Now we can give the application some data to process,

==========

Unzip the folder testpipeline_simple_11.edr which is present in the directory OpenRateSimple\Data\Simple

After a few seconds you should see a ".dump" file and an ".out" file created

============

Configuration

=============

This is a very simple pipeline. It just enriches the input record with a zone
destination based on a longest prefix match.

=============
OpenRate reads the configuration file "ConfigData/Simple/prefixdest.dat" on
startup, and uses an in-memory table to perform the match and enrichment.


The configuration is read on each startup, when you tell the framework to
reload it (using the built-in telnet based configuration client), or can be
configured to auto-refresh on a periodic basis.





