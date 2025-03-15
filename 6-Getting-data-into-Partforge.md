# Getting Data Into PartForge

There are many ways to get data into PartForge. This reflects the many different workflows that exist in a manufacturing organization. In this section we look at some of the techniques, ranging from simply entering the same type of data over and over again at a dedicated terminal to fully automated uploads without logging in.

## Directly Entering Data Into Forms

This is probably the most common way to enter data. A user simply logs in and clicks on either the Parts or the Procedures link at the top and then locates the part type and clicks New. The user fills in a form and clicks Save New. See the [guide for adding new Parts](4-Guide-for-Technician-Users#adding-a-new-part-with-a-new-serial-number).

A variation on this is the dedicated [Data Terminal station](3-System-Administration-and-User-Management#using-the-data-terminal-user-type) that is meant to be communal. For example, if there is test station that is used by many people during the day to enter data that you might normally use a log book for, then you can setup a PartForge user type of Data Terminal. This type of user can be configured to only interact with a small subset of Parts and Procedures. The terminal is logged-in with a communal username and password and normally stays logged-in continuously. When you enter data, you are asked to select your user ID (honor system) from a dropdown.

## Entering Form Data with a USB Input Device

Some measurement products like micrometers can be purchased with a USB cable that plugs into a PC and behaves like a keyboard input device. At the push of a footswitch or button, the device can virtually type a number followed by the Enter key for each measurement. This type of data entry can be done by designing your PartForge Definition to have consecutive input fields for the data items you need to enter. A user would manually select New to open a new input form, position the cursor in the first receiving field, then as the footswitch or button is pressed, the number is entered into the field and the virtual Enter key press advances the focus to the next field. For an example of this, do a web search for "Mitutoyo USB Input Tool."

## Fetching Data into Input Fields from an External Program using Flask

Another technique for populating an input form is to include buttons or links within your form that can fetch data from an external source and automatically insert the returned data into form fields. This technique is useful when your form has both fields that the user must manually enter and fields that are generated automatically by a separate process. This includes the case of simply running a program on the same computer and returning the results to your form.

Since PartForge runs in a browser, it cannot directly execute programs on the client computer. So to accomplish this, we need to setup a simple webservice that your browser can interact with. This "micro" webservice will act as an intermediary and receive the request on a specific port, then execute your program, format, and return the data to your form. The following subsections describe the process of setting up such a server and configuring your PartForge form to call it.

### Creating a Webservice for your Program using Python Flask

The first step to making it possible to call your program from a form in PartForge is to setup a python flask server.

1. Follow the official [Flask Installation Instructions](https://flask.palletsprojects.com/en/master/installation/). Note that this requires that you also have Python 3.6+ installed. Use the virtual environment option for installation.

2. Once you have created your project environment (myproject in the linked instruction) and installed Flask (using pip install Flask), you need to

   ```
   pip install flask_cors
   ```

   from the command line. This installs the CORS library for flask to enable your browser to talk to this webservice on a different domain than your PartForge installation.

3. Next, create the file ```myflaskserver.py``` with the following contents:

   ```python
   from flask import Flask
   import json
   import subprocess
   from flask_cors import CORS, cross_origin
   import re
   app = Flask(__name__)
   cors = CORS(app)   # Cross-origin Resource Sharing enabled

   # respond to http://127.0.0.1:5000/1
   @app.route('/1')
   def myhandler1():

       # run the command (or your own)
       out = run_command("ping google.com")[0]
       out = out.decode("utf-8") # convert from byte data to utf-8 string.
       pingtime_ms = re.search("Average = ([0-9]+)ms", out).group(1)
       print(out, pingtime_ms)

       # prepare output as a json response.
       data = {}
       data["float_field1"] = pingtime_ms
       data["enum_field1"] = str(1)
       data["datetime_field"] = '02/10/2021 00:00'
       data["boolean_field1"] = '0'
       data["raw_ping_results"] = out
       return json.dumps(data)

   def run_command(cmd):
       """given shell command, returns communication tuple of stdout and stderr"""
       return subprocess.Popen(cmd,
                               stdout=subprocess.PIPE,
                               stderr=subprocess.PIPE,
                               stdin=subprocess.PIPE).communicate()
   ```

   This code will be called by the flask server when a request comes in on port 5000. It runs your program (or pings google in this example), extracts the output, and returns it to the caller packaged up as a [JSON](https://en.wikipedia.org/wiki/JSON) object.

4. Next, create the file ```myflaskserver.bat``` with the following contents:

   ```
   set FLASK_APP=myflaskserver.py
   flask run
   pause
   ```

5. Run  ```myflaskserver.bat``` to start the server.

6. To test the server, open a browser and go to  http://127.0.0.1:5000/1. You should see a JSON response like this:
   ![image-20210208064536065](images/image-20210208064536065.png)
   If you have problems with this, you may need to make sure that port 5000 is not being blocked or used by another process. This will probably require you to open a port through a firewall.

   The IP address 127.0.0.1 corresponds to the address of the computer your browser is running on. You could also set up this flask server to run on a completely separate computer. In that case, you would want to ensure that a fixed IP address has been assigned to that machine by your administrator. Also, the port number (5000) is the default for flask, but that can be changed if needed. Finally, regarding the path "/1" at the end of the address, you can add additional paths to your server by adding functions like so:

   ```python
   @app.route('/measurernoise')
   def myhandler_measurenoise():
       ...
   ```

    This would be accessed as http://127.0.0.1:5000/measurenoise.

7. In the above response, we are returning a number of fields. At least one of the field names should correspond to a fieldname in your PartForge definition.

### Adding the "Fetch" Button to your PartForge Definition

Now that you have a webservice running, you need to add something for your user to click in PartForge.

1. Go to the Definition editor in PartForge, Edit the definition and [add a new item to the Data Dictionary](5-Guide-for-Engineers-Definition-Authors#editing-definitions-data-dictionary).
   ![image-20210208071127698](images/image-20210208071127698.png)

2. Create a field with the name ```float_field1```. In the ```editinstructions``` box for the dictionary entry, add a button by entering the html snippet

   ```html
   <button onclick="return fetchJsonIntoInputs('http://127.0.0.1:5000/1')">Fetch Data</button>
   ```


   ![image-20210208072010831](images/image-20210208072010831.png)

The reason we are adding this to the ```editinstructions``` field is so that this button is only shown to your user when they are editing the form. This button and any other instructions you place here are not shown when just viewing the data after it is entered.

3. Click done, then add it to the form layout, and save the changes to your Definition.

4. Back on the [Definition View page](5-Guide-for-Engineers-Definition-Authors#the-definition-view-page), click the Preview button to open a testing version of the form. You will see your button:
   ![image-20210208072720101](images/image-20210208072720101.png)

5. If you click Fetch Data, this will open up an import dialog that will contact the server and return the results:
   ![image-20210208072900766](images/image-20210208072900766.png)
   In this example, we tossed in a bunch of extra fields in the server response to illustrate what is going on. The only field that will be imported in this example is ```float_field1```. since it is the only one that matches the name of a field in your definition. Click OK to load the matching field into your form.

Most field types can be imported in the above way. Boolean types are imported as a 0 or 1. For enum types, it is the key value of the enum that should be returned from your server.

In this example, the ```<button>``` element was used, however you could also do something like this:

```html
<a href="#" onclick="return fetchJsonIntoInputs('http://127.0.0.1:5000/1')">Fetch Data</a>
```

## PartForgeLink.exe - Automatic Uploading to PartForge

Sometimes it is best to fully automate uploading of complex Parts and Procedures rather than entering the data through an input form. This approach is especially useful when a time-consuming Procedure has complex analyses and dozens of numbers associated with it, as well as files, graphics, or photos you want to upload.

PartForgeLink.exe is a VB.NET Windows program that takes a file (a `.pforgex` file) containing the data you want to upload to PartForge and it processes the upload, including the uploading of associated comments and attachments. This is meant to be used in association with your own custom test program that creates this `.pforgex` file, then lauches PartForgeLink to complete the uploading.

### Building and Deploying PartForgeLink

PartForgeLink is built with Visual Studio Community 2019. Later versions should work too. The  project is bundled with the PartForge repository and appears in the ```PartForgeLink``` directory. The project includes a built version of ```PartForgeLink.exe``` in the location ```PartForgeLink\VBNETProject\bin\Release``` which you can use directly as the ```[install directory]``` referenced in the following section. To build the project yourself, download Visual Studio Community 2019, open the project file ```PartForgeLink.vbproj``` and build the Release version (select Release on the tool bar, then build). This  will create or update the files ```PartForgeLink.exe``` and ```PartForgeLink.ini``` in the ```PartForgeLink\VBNETProject\bin\Release``` folder.

### PartForgeLink.ini

You must tell PartForgeLink where your PartForge server is located by editing  `[install directory]\PartForgeLink.ini` and setting this  entry:

```ini
PartForgeLoginUrl=http://localhost/partforge/user/login?table=user
```

This is the URL in the address bar of your browser when you go to the login page.

PartForgeLink will look for `PartForgeLink.ini` in the "Current" directory. This is normally the directory from which you launch `PartForgeLink.exe`. If you are launching from a python script, the current directory might be the location of your script instead. In this case, you would need to place `PartForgeLink.ini` in the directory with your script, or alternatively have your script set the current directory before launching PartForgeLink like this:

``` python
os.chdir("C:\\MyPartForgeLink")
os.startfile("C:\\MyPartForgeLink\\PartForgeLink.exe")
```

In this example, the install directory location `[install directory]` is `C:\\MyPartForgeLink` .

### PartForgeLink Usage

PartForgeLink works like this:

1. Suppose you have a test Procedure that has this Definition:
   ![image-20201002072645135](images/image-20201002072645135.png)

   This is a test Procedure that  has three custom fields: *hover_test*, *low_battery_test*, and *post_hover_battery_temperature*. The Procedure is linked to a Drone object through the Component named *drone*. This means that you normally create this Procedure from the *drone* page.

   To enter this manually, you would normally go to the page for drone serial number XTD001 and select Add Flight Test from the [Add New Procedure](4-Guide-for-Technician-Users#adding-a-new-procedure-to-a-part) dropdown. The input form looks like this:

    ![image-20201002073333571](images/image-20201002073333571.png)

2. To automatically upload this Flight Test procedure instead of adding it manually, you would write and run your own script or program that creates a special XML file containing the header and field data that identifies the type of object you are creating (Flight Test), along with all the input values that would normally be entered manually. This is just a plain text file that has the extension `.pforgex`. Put this in the location `[install directory]\PendingUploads\`. For example, here is a file called `FlightTest_2020_10_02.pforgex` that contains the same information, plus some files to upload.:

    ```xml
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
    The ```header``` element in this `.pforgex` file contains the value `typeobject_id` (=9) which matches the Type Object ID on the Definition page and indicates what type of object you are sending to PartForge. The `effective_date` is the same as indicated in the manual input form. For `disposition`, the valid values are `Pass`, `Fail`, `Review`, `Invalid` `InProcess`, `SignedOff`, `Pass|Fail`, `Pass|Review`, `Pass|Invalid`, `Pass|InProcess`, and `Pass|SignedOff`. For the special values like `Pass|Review`, PartForge will automatically select a disposition of `Pass` if there are no errors, or the value (`Needs Review` in this case) after the separator if there are errors. The `title` element and value is optional. The data section contains the values from the automated tests. The boolean values `hover_test` and `low_battery_test` are entered as 1 or 0. The `comment` element is optional, but when it is present as it is here, it will also post a comment to the newly created procedure with the indicated text. Furthermore, the optional `fileattachment` elements cause the indicated files to be uploaded and attached to the newly created comment. This is a common structure for an automated test result where an object is created in PartForge with structured fields stored directly in the Procedure object, and support data (graphs, documents, photos, etc) attached to an associated comment. The file specification can be absolute or relative to `[install directory]\PendingUploads\`.

3. Once the `.pforgex` file is written, you launch PartForgeLink.exe either manually, or have your script do it automatically. This looks in the [install directory]\PendingUploads\ directory for  any`.pforgex` files and if any are found, asks if you would like to send them to PartForge. When multiple files are present, they are uploaded in the order shown. This process is interactive as it requires the operator to log in with their credentials.

    ![image-20201008061635921](images/image-20201008061635921.png)
    ![image-20201008061951976](images/image-20201008061951976.png)

4. Once the data is sent to PartForge, the `.pforgex` files are prefixed with the current timestamp and moved to the `[install directory]\CompletedUploads\` directory. You are then asked if you would like to open the newly created procedure (or part) in a browser.
    ![image-20201008062647644](images/image-20201008062647644.png)

5. If you click yes and log in you can see the results from the upload:
    ![image-20201008062908295](images/image-20201008062908295.png)

### Comments about the Workflow

While PartForgeLink can be used to create new Part objects with new Serial Numbers, it is much more common to use PartForgeLink to creating new Procedure objects for existing Parts. The assumption is that Parts get into the system via manual means: for example a person that assembled the Part enters it, or a person receiving a purchased Part enters it.

If you are using PartForgeLink to upload or modify data on a Part object, then you must include enough information in the header to uniquely specify the target.  For example, you could include just the tag`<itemobject_id>`, or alternatively, both the  `<item_serial_number>` and `<typeobject_id>` tags in the header section. If the Part does not exist in the system, a new one will be created. If it does exist, a new version will be created if there are any changes. 

If you are creating a new version of an existing Part and you are explicitly specifying the effective date, make sure the effective date is later than the current version of the Part. If you have multiple uploads at a time targeting the same Part, be aware that the uploads are performed in the order shown in the list in the PartForgeLink app. Starting with version 1.3.0.0 of PartForgeLink, the list is sorted by effective date. But prior to this version, the sorting was by filename. Another option is to leave effective_date blank. This will assign the date and time of the upload and, under the right conditions, merge the uploads into a single Part Version. This is useful if you have distinct process on the PC that each create their own `.pforgex` file and you want to upload them at the same time and have all the fields appear in a single version. 

If you want to add a new comment or attachment to an existing Part, include the comment block in your `.pforgex` file.

### Format Notes

- Note that the date/time formats are somewhat flexible and only require that .NET DataTime.TryParse and php strtotime() understand it. An example of where it is picky is the date order since `MM/DD/YYYY HH:MM` or `YYYY-MM-DD HH:MM` are fine, but *not* `MM-DD-YYYY HH:MM`.

- Fields that contain general text, like the comment text field `<text><![CDATA[Pumping Curve Result Files.]]></text>`, usually need to be enclosed (as shown) in the standard XML "character data" wrapper. In this case you prefix your text with "`<![CDATA[`" and end it with "`]]>`". In fact, bracketing the field values with "`<![CDATA[`" and end it with "`]]>`" is not special to text fields, rather it is part of the XML standard and allowed for any XML "tags". This can come in handy for file or path names with characters like `<`, `>`, or `&`.

- For `attachment` type field uploads, you use place a `<comment>` tag inside the corresponding `<field>` tag like this:

  ```xml
  <measurement>
  ...
    <data>
      ...
      <field name="my_logfile_field">
        <comment>
          <text><![CDATA[Battery Temperature Log.]]></text>
          <fileattachment>C:\MyDataLocation\Log_2020-10-02-0732.png</fileattachment>
          <fileattachment><![CDATA[C:\MyDataLocation\R&D_0732.csv]]></fileattachment>
        </comment>
      </field>
      ...
    </data>
  </measurement>
  ```

  If the definition for this object has a field called `my_logfile_field` of the type `attachment` then the comment text and the two files will be uploaded to that field.
  
- If you use the tag `<force_new_object_or_version>` in the `<header>` section, you can update existing procedures versions instead of creating a new procedure. To do this, you include `<force_new_object_or_version>version</force_new_object_or_version>` in the header section of your `pforgex` file along with an `<itemobject_id>` tag containing the ID of the procedure you want to update. You may need to use the [Serial Number API Call](7-Getting-data-out-of-Partforge#get-serial-numbers) and the [Get Procedures API Call](7-Getting-data-out-of-Partforge#get-all-comments-for-a-specific-itemobject-id-or-typeobject-id) to get the right itemobject_id.

### Advanced Technique: Locking and Adding Custom Error Messages to Uploaded Fields

The Definition entries for fields in PartForge allow *maximum*, *minimum*, and *required* attributes that automatically generate validation messages when a value is outside range or missing when required. When data is automatically uploaded using PartForgeLink.exe, it is sometimes better for the uploading program to make it's own decisions about whether a value is good or not. (For example pass/fail criteria might not be a simple minimum or maximum value that never changes.)  Also it may be desirable to lock some upload fields to prevent further tampering.

There is a special element located in the `<data>` section of the `.pforgex` file that can be used for applying these special attributes to the uploaded fields. Here is an example:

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
* It locks the field "measurement_text_field1" so that this field cannot be edited by users. Note that the field locks are done at the field level, so you are still able to edit fields that are not explicitly locked.

Note that dictionary overrides are stored permanently in the uploaded record and cannot be changed once uploaded.

## Import from CSV

For Administrator-type users, you can bulk import data from a Comma-separated Values (CSV) file. This is useful if you have records in a spreadsheet that you want to import as one object per row. It is also useful for bulk changes where you export to a spreadsheet, make your changes to all the records using Excel, then  Import from CSV using the ReplaceFields action.

It is recommended to do test imports with only one or two records before attempting to import a large number of records. If something goes wrong, it will be much easier to clean up if you only need to delete one or two objects.

1. From the Parts or Procedures tab, click Import from CSV and read the instructions. You will be asked to prepare a CSV file in a specific format.
2. After creating your file and selecting it from the Import from CSV page, click Upload and Preview.
3. At the top of the next page, select the type of object you are importing using the drop-down.
4. Each column in the table represents a column in your CSV file. The drop-down selector for each column contains a list of field names in your PartForge definition for the object type you selected at the top of the page. For each column you want to import, select the destination field using these drop-downs. Assign only the ones you want to import.
5. If you do not assign a column to the IMPORT_ACTION field, then it is assumed that the action is NewObject which creates one new PartForge object per row in your CSV file. With the ReplaceFields action, each column you identify will replace the value in the PartForge object that is identified by the `itemversion_id` value. Like the ReplaceFields action, the NewVersion action also updates the values for a given object in PartForge, but it does this by creating a new version of the object.
6. Pay attention to the messages in the left-most column (Import Messages) for any instructions. Don't attempt to import until this messages column is empty. For example, with the NewObject  action, you normally need to at least identify a column with the date and another with the `item_serial_number`.
7. Click Import Now to complete the import.

