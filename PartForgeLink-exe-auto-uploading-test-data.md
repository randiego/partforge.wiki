---

---

# Getting Data Into PartForge

There are any ways to get data into PartForge.  This reflects the many different workflows that exist in a manufacturing organization.  In this section we look at some of the techniques, ranging from simply entering the same type of data over and over again at a dedicated terminal to fully automated uploads without logging in.

## Directly Entering Data Into Forms

This is probably the most common way to enter data.  A user simply logs in and clicks on either the Parts or the Procedures link at the top and then locates the part type and clicks New.   The user fills in a form and clicks Save New.

A variation on this is the dedicated data entry station that is meant to be communal.  For example, if there is test station that is used by many people during the day to enter data that you might normally use a log book for, then you can setup a PartForge user type of **DataTerminal**.   This type of user can be configured to only interact with a small subset of Parts and Procedures.  The terminal is logged in with a communal username and password and normally stays logged-in continuously.  When you enter data, you are asked to select your user ID (honor system) from a dropdown. 

## Entering Form Data with USB Input Tool

Some measurement products like micrometers can be purchased with a USB cable that plugs into a PC and behaves like a keyboard input device.  At the push of a footswitch or button, such a device can virtually type a number followed by the Enter key for each measurement.  This type of data entry can be done by designing your PartForge form definition to have consecutive input fields for the data items you need to enter.  A user would manually select New to open a new input form, position the cursor in the first receiving field, then as the footswitch or button is pressed, the number is entered into the field and the virtual Enter key press advances the focus to the next field.  For an example of this, do a web search for "Mitutoyo USB Input Tool."

## Fetching Data directly into an Input Form From a Webservice or External Program

With this technique, the operator manually creates a new Part or Procedure from within PartForge, but for some of the fields, they click a button or link which gets data from an external source and inserts the returned data directly into the edit fields. This may be appropriate if data comes from multiple sources and takes only a few seconds to acquire and the acquisition process or more interactive.



## PartForgeLink.exe - Automatic Uploading to PartForge

Sometimes it is best to fully automate uploading of complex Parts and Procedures rather than entering the data through an input form.  This approach is especially useful when a time-consuming Procedure has complex analyses and dozens of numbers associated with it, as well as files, graphics, or photos you want to upload.

```PartForgeLink.exe``` is a VB.NET Windows program for uploading Parts and Procedures to PartForge.  This is useful when you have an automatic test program that generates output data that needs to be associated with a specific serial number in PartForge.  

### Building and Deploying PartForgeLink

PartForgeLink is built with Visual Studio Community 2017. Later versions should work too.  The  project is bundled with the PartForge repository and appears in the ```PartForgeLink``` directory.  The project includes a built version of ```PartForgeLink.exe``` in the location ```PartForgeLink\VBNETProject\bin\Release``` which you can use directly as the ```[install directory]``` referenced in the following section.  To build the project yourself, download Visual Studio Community 2017, open the project file ```PartForgeLink.vbproj``` and build the Release version (select Release on the tool bar, then build).  This  will create or update the files ```PartForgeLink.exe``` and ```PartForgeLink.ini``` in the ```PartForgeLink\VBNETProject\bin\Release``` folder.  

You must tell PartForgeLink where your PartForge server location is by editing  ```[install directory]\PartForgeLink.ini``` and setting this  entry:

```
PartForgeLoginUrl=http://localhost/partforge/user/login?table=user
```

This is the URL in the address bar of your browser when you go to the login page.

### PartForgeLink Usage

PartForgeLink works like this:

1. Suppose you have a test procedure of the form given by this Definition:
   ![image-20201002072645135](images/image-20201002072645135.png)
   
   This is a test procedure that  has three fields: *hover_test*, *low_battery_test*, and *post_hover_battery_temperature*.   The procedure is linked to a Drone object through the component named *drone*.  This means that you normally create this procedure from the *drone* page.
   
   To enter this manually, you would normally go to the page for drone serial number XTD001 and select Add Flight Test from the Add New Procedure dropdown.   The input form looks like this:
   
    ![image-20201002073333571](images/image-20201002073333571.png)
   
2. To automatically upload this Flight Test procedure instead of creating it manually, you would write and run your own script or program that creates a special XML file containing the header and field data that identifies the type of object you are creating (Flight Test), along with all the input values that would normally be entered manually. This is just a plain text file that has the extension ```.pforgex```.  Put this in the location ```[install directory]\PendingUploads\```. For example, here is a file called ```FlightTest_2020_10_02.pforgex``` that contains the same information, plus some files to upload.:

    ```
    <measurement>
       <header>
        <title>FlightTest_2020_10_02</title>
        <effective_date>10/02/2020 07:32</effective_date>
        <typeobject_id>9</typeobject_id>
        <disposition>Pass</disposition>
      </header>
      <data>
        <field name="drone">XTD001</field>
        <field name="hover_test">1</field>
        <field name="low_battery_test">1</field>
        <field name="post_hover_battery_temperature">56</field>
      </data>
      <comment>
        <comment_date></comment_date>
        <text><![CDATA[Battery Temperature Log.]]></text>
        <fileattachment>C:\MyDataLocation\FlightTest\FlightLog_2020-10-02-0732.png</fileattachment>
        <fileattachment>C:\MyDataLocation\FlightTest\FlightLog_2020-10-02-0732.csv</fileattachment>
      </comment>
    </measurement>
    ```
    The ```header``` element in this ```.pforgex``` file contains the value ```typeobject_id``` (=9) which matches the *Type Object ID* on the *Definition* page and indicates what type of object you are sending to PartForge.  The ```effective_date``` and ```disposition``` element are the same values as indicated in the manual input form.  The ```title``` element and value is optional.  The data section contains the values from the automated tests.  The boolean values ```hover_test``` and ```low_battery_test``` are entered as 1 or 0.  The ```comment``` element is optional, but when it is present as it is here, it will also post a comment to the newly created procedure with the indicated text. Furthermore, the optional ```fileattachment``` elements cause the indicated files to be uploaded and attached to the newly created comment.   This is a common structure for an automated test results where an object is created in PartForge with structured fields stored directly in the procedure  object, and support data (graphs, documents, photos, etc) attached to an associated comment.
    
3. Once the ```.pforgex``` file is written, you launch ```PartForgeLink.exe``` either manually, or have your script do it automatically.  This looks in the ```[install directory]\PendingUploads\``` directory for  any```.pforgex``` files and if any are found, asks if you would like to send them to PartForge.  This process is interactive as it requires the operator to log in with their credentials.
   
    ![image-20201008061635921](images/image-20201008061635921.png)
![image-20201008061951976](images/image-20201008061951976.png)
    
4. Once the data is sent to the PartForge, the ```.pforgex``` files are prefixed with the current timestamp and moved to the ```[install directory]\CompletedUploads\``` directory.  You are then asked if you would like to open the newly created procedure (or part) in a browser.
    ![image-20201008062647644](images/image-20201008062647644.png)

5. If you click yes and log in you can see the results from the upload:
    ![image-20201008062908295](images/image-20201008062908295.png)

### Comments about the Workflow

While PartForgeLink can be used to create new Part objects with new serial numbers, it is much more common to use PartForgeLink to creating new Procedure objects for existing Parts.   The assumption is that Parts get into the system via manual means: for example a person that assembled the Part enters it, or a person receiving a purchased Part enters it. 

### Format Notes

- Note that the date/time formats are flexible and only require that .NET DataTime.TryParse and php strtotime() understand it.  For example, ```12/18/2013 14:13:01.2345``` works too.
- Fields that contain general text, like the comment text field ```<text><![CDATA[Pumping Curve Result Files.]]></text>```, usually need to be enclosed (as shown) in the standard XML "character data" wrapper.  In this case you prefix your text with "```<![CDATA[```" and end it with "```]]>```".  (In fact, bracketing the field values with "```<![CDATA[```" and end it with "```]]>```" is not special to text fields, rather it is part of the XML standard and allowed for any XML "tags".)

### Optional: Locking and Adding Custom Error Messages to Uploaded Fields

The definition entries for fields in PartForge allow *maximum*, *minimum*, and *required* attributes that automatically generate validation messages when a value is outside range or missing when required.  When data is automatically uploaded using PartForgeLink.exe, it is sometimes better for the uploading program to make it's own decisions about whether a value is good or not.  (For example pass/fail criteria might not be a simple minimum or maximum value that never changes.)  Also it may be desirable to lock some upload fields to prevent further tampering.

There is a special element located in the ```<data>``` section of the `.pforgex` file that can be used for applying these special attributes to the uploaded fields.  Here is an example:

``` <measurement>
 <header>
   <typeobject_id>129</typeobject_id>
   <disposition>Pass</disposition>
 </header>
 <data>
    <field name="demo_part">DEM005</field>
    <field name="measurement_text_field1">This is the text</field>
    <field name="measurement_float_field1">2.123</field>
    <field name="measurement_boolean_field1">1</field>
    <field name="dictionary_overrides">
      <![CDATA[
        {
          "measurement_float_field1":{
            "error":"This value should be < 2 for this type of procedure",
            "subcaption":"< 2"
          },
          "measurement_text_field1":{
            "locked":1
          }
        }    
      ]]>
    </field>
 </data>
 </measurement>
```
This example uses the special field that contains a  [json](http://en.wikipedia.org/wiki/JSON)-formatted "object" that overrides the normal behavior of uploaded fields. In this example, the dictionary_overrides field does the following:
* It sets an error message "This value should be < 2 for this type of procedure" for the field "measurement_float_field1". The text string provided here is actually HTML, so if you need any special characters, you can encode them using standard HTML. (note that setting an error message for any field also locks that field so a user will not be able to edit it.)
* It replaces the standard subcaption for "measurement_float_field1" with the alternate subcaption "< 2".
* It locks the field "measurement_text_field1" so that this field cannot be edited by users.  Note that the field locks are done at the field level, so you are still able to edit fields that are not explicitly locked.

Note that dictionary overrides are stored permanently in the uploaded record and cannot be changed once uploaded.

