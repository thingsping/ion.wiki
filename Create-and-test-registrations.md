Using this utility, you can create registrations for the test entities. This script also serves to test the basic registration related features. 

Open the file test_registrations.py and change the value of 
    srv_addr="http://172.21.20.106:5000"

to 
    srv_addr=<your_servers_ip:port>

    run python test_registrations.py

This will create registrations for the entities created using the previouscreatecredentials script. 

This will also try to register with bad credentials and try to register entites which are not known to the server and cheks the test results prints a summary of the test results in the end. 
