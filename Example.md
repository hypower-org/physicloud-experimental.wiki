# Simple File Transfer and Clustering

**After the Raspberry Pis and host computer have been properly set up and connected, the executable PhysiCloud file must be transferred onto each Raspberry Pi and started up via an SSH command line.**

1. Transfer the file onto each Pi using Secure Copy (SCP) in the terminal
     * "scp 'file location' pi@'ip address':~ " where 'ip address' is the IP of the Pi you are transferring the file to
     * For example: scp /home/erg/PhysiCloudLauncher.jar pi@10.42.0.50:~
2. Transfer the configuration JSON file onto each file using the same method, editing the IP address field if necessary  
3. SSH into each Pi and run the launcher using the below command
     * "java -jar PhysiCloudLauncher.jar 'configFile'" where 'configFile' is the name of the JSON config file

PhysiCloud should now be running on each Raspberry Pi and all devices running the launcher should automatically cluster.