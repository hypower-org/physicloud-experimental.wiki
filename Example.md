# Simple File Transfer and Clustering

**After the Raspberry Pis and host computer have been properly set up and connected, the executable PhysiCloud file must be transferred onto each Raspberry Pi and started up via an SSH command line.**

1. Transfer the file onto each Pi using Secure Copy (SCP) in the terminal
     * "scp 'file location' pi@'ip address':~ " where 'ip address' is the IP of the Pi you are transferring the file to
     * For example: scp /home/erg/PhysiCloudLauncher.jar pi@10.42.0.50:~
2. Transfer the configuration JSON file onto each file using the same method, editing the IP address field if necessary  
3. SSH into each Pi and run the launcher using the below command
     * "java -jar PhysiCloudLauncher.jar 'configFile'" where 'configFile' is the name of the JSON config file

PhysiCloud should now be running on each Raspberry Pi and all devices running the launcher should automatically cluster.


# Interacting with the PhysiCloud Framework


Alternatively, a user can run an interact with the PhysiCloud framework using Clojure code found in the  [PhysiLang repository](https://github.com/hypower-org/physilang).  


1. Import the PhysiLang repository into the Eclipse IDE. Using the three steps above, start PhysiCloud on the Raspberry Pi systems.  
2. In the PhysiLang project, open experimental.clj, right click on the code, and select "Run As" -> "Clojure Application".  
3. A Clojure REPL (Read Eval Print Loop) will begin next to the Console in Eclipse. Right click on experimental.clj once again, then select "Clojure" -> "Load file in REPL".  
4. In the REPL, change namespace to physilang.experimental.  
    * (ns physilang.experimental) and then press "Enter"  
5. Now, invoke the start function to run the function "pc-runtime"  
    * (.start pc-runtime) and then press "Enter"  
6. In the console, PhysiCloud should now start on the user's machine and cluster with the Rasperry Pi's that are already running PhysiCloud.  
7. From here, a user can interact with the PhysiCloud framework with Clojure function calls. For example, to query the system for a specific resource, a user would type (.isResourceAvailable pc-runtime "temp.0"). If this resource is available, the function would return "true" and print to the REPL. To subscribe to said resource, a user would type (.subscribeToResource pc-runtime "temp.0"). To unsubscribe, simply replace ".subscribeToResource" with ".unsubscribeFromResource" in the previously stated function call.  
8. To safely halt PhysiCloud on all enabled systems, type (.stopAll pc-runtime) in the Clojure REPL, followed by "Enter".  


