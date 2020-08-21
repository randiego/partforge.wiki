# Introduction to PartForge

Imagine you have a company that makes high-end drones and you need to keep track of the components and test data for each drone and it's subcomponents.  Each of these components has a history and passe though a number of hands and processes on the way to becoming part of the final product.   Even after the final product is assembled and shipped to a customer, the story doesn't end.  The complete history of the product continues to grow as it serviced or upgraded.  The data that records this history is a mix of serial numbers, comments, pdf files, photos, etc.   You have a number of people that handle the incoming inspection, assembly, and test of the all the components that eventually get assembled into a final functioning drone.  What you would like to have is way to capture all this history and configuration information in a format that matches the structure of the product itself.  Here is how you would do that with PartForge.

Here is the indented breakdown of the major components of a drone:

Done System Ready-to-ship
    Battery Pack(s)
    Drone
        Tested Camera
            Camera
        Camera Gimbal (optional)
        Drone Fuselage w Motors
        Main Board
    Transmitter/Remove


Some of these components are simply purchased from outside vendors and others are built in house.

In receiving inspection, Sarah Greene recieves the following components, inspects them, and sends them to stock:

1. Battery Packs.  These come from an outside vendors already with serial numbers.  Each also comes with a test sheet with various bits of information.  Sarah logs into PartForge and then for each pack, she selects Create New Part (Battery Pack) from the Parts tab and enters the current date, the serial number for the  battery pack, selects the cell manufacturer (also on the test sheet), and enters the mAh capacity, also printed on the test sheet and clicks Save New.  [NEED DEFINITION FOR THIS].  There is other test data present on the sheet that came with the battery pack, so for this, Sarah scans the sheet to a PDF and attaches this to a comment for this part and tosses the sheet.  This is done for each battery pack in the shipment.  All go to stock.

Here is what the entries look like in PartForge.






2. Camera.  Sarah also receives a shipment of Cameras.  These go into


[RANDY: Another way to handle this is to follow just a few of the components through the system.  Maybe pick two representative objects: One with a manufacturer serial number like the battery pack.  Follow that to maybe a test.  Then the main board (which has a revision number and an electronic test with a report.)]  Finally the contructed drone which is built in house and has an in-house serial number which the system autoassigns.