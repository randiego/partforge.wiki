# Guide for Technician Users

## What is PartForge?

The purpose of PartForge is to help keep track of part and assembly information as they are built and tested on their way to becoming a finished product. Instead of having test data, photos, spreadsheets, and notes scattered around different locations, this information is attached to the part or assembly in PartForge by Serial Number and can be browsed by anyone.

To use PartForge, you log in with your own account. This way, when you make changes or leave comments or post photos, the system keeps track of who and when, like a laboratory notebook would. You, or anyone else can browse the timeline like you might browse Facebook or a messaging app.

## Parts and Procedures

Before taking a tour of PartForge, we need to look at some basic concepts.

The main object in PartForge is a Part. Each Part in PartForge has a dedicated page. A Part always has a Part Number and a Serial Number.

In addition to Parts, there are Procedures which are associated with Parts. Procedures do not have Serial Numbers. Instead they have a date and time and are attached to Parts. In many other ways, Procedure are very similar to Parts. Think of Procedures as recording the results of things like performance tests or processing steps that might be performed one or more times on the same Part.

![image-20210806222136516](images/image-20210806222136516.png)

When you add or edit a Part, it may have different input fields depending on the Part Number. Some Parts may have only a few input fields while other have dozens or even hundreds of fields. The appearance of the input form for a specific Part Number is configured by an engineer who creates the Definition of the form. The same is true for Procedures. Each different type of Procedure has it's own unique fields and form layout.

## Using PartForge

When you use PartForge as a technician, you will normally do one of the following things:

- You enter a new Part into the system with a new Serial Number. You will either create a new Serial Number for the Part or enter an existing Serial Number for a Part that has already been serialized. In addition to filling out fields in the Part's input form, entering a new Part into the system may involve attaching a datasheet or posting photos and comments.
- You locate an existing Part in the system and add or change fields. This might also include attaching photos or adding comments for a QC inspection step.
- You run a test or process and record the results in a Procedure that is associated with a Part.

In this section we will take a tour of PartForge to see how to these activities are done.

### Registering for an Account and Logging In

When you browse to your organization's PartForge page, you are shown a login page:

![image-20210806222314243](images/image-20210806222314243.png)

If you don't yet have an account, then click the button to register. You will be asked to enter your name and create a username and password. You also need to enter a valid email address that you have access to at work.

![image-20210803075454278](images/image-20210803075454278.png)

After clicking OK, the new account request will be sent to a system administrator for approval. When you receive an email from the approver, you are ready to log in.

### List of Part

When you log in, you see the List of Parts page. You can always return to this page by clicking the Parts link at the top.

![image-20210804062857518](images/image-20210804062857518.png)

### Part View Page

In the List of Parts (above) you can use the "Showing:" selector to pick the type of Part to see. To go to the page for one of the parts, click the Serial Number link. You can also use the Search bar and button if you already know the Serial Number of the Part you are looking for.

![image-20210818064526891](images/image-20210818064526891.png)

This will take you directly to the matching Part View page.

![image-20210805081655053](images/image-20210805081655053.png)

#### Part Data (Left Panel)

The left panel of the Part View page shows data for this particular part. It might also show instructions for how to enter the data. Click the Edit button to open the input form to start editing this information. There are also buttons and links for navigating to other locations.

![image-20210805075700884](images/image-20210805075700884.png)

#### Timeline (Right Panel)

The right panel is the timeline. It contains all the comments, Procedures, and changes to this part since it was created. The most recent posts or actions are at the top of this list. This list can become very long for more complex assemblies.

![image-20210806074246027](images/image-20210806074246027.png)

Looking closely at the example above, you can read the history of this Part by starting from the bottom:

1. The part was created by Justin Brown on May 19.
2. On Aug. 4, the Administrative user edited the data and filled-in five of the values.
3. A little later, Justin Brown added the comment "Photos as received...". He did this by clicking the Add Comment or Attachments button. He then attached two photos he took to that comment.
4. At 7:38, Sarah Greene added this part to another part called "Xtreme III Drone" with the Serial Number XTD002. To go have a look at that part, you can click the blue link.
5. On Aug 5th at 8:09, Albert Lee added a new procedure by clicking on the Add New Procedure link at the top and Selecting "Add Program and Boot Main Board" from the dropdown. When he filled out the form for that procedure, he set the Disposition field to "Pass".
6. Finally, the last thing to happen to this Part was at 8:11 when Albert Lee edited the Part data and filled in the Firmware Version field.

### Edit an Existing Part

![image-20210806222402881](images/image-20210806222402881.png)

if you click the Edit button in the upper left of the [Part View Page](#part-view-page), an edit form opens up to let you modify the information in left panel.

![image-20210806074910855](images/image-20210806074910855.png)

The first thing you need to add is the Effective Date (and time). Normally this is the current time, so you can just click the Now button. You can then add or change any of the other fields. For example, let's change the field called Firmware Version from "5.4.3" to "5.4.4"  and click Save New Version.

After saving, you will see a new version shown in the right panel:

![image-20210806083248740](images/image-20210806083248740.png)

If you added this version my mistake or entered something wrong, you can use small Edit and delete "X" button to the right of the version. These two buttons are only available for about a day after you add the version  After that, only an Administrator user can change a version. Normally you will use the large "Edit" button on the left panel when you add or change values.

### Adding Comments, Files, and Photos

![image-20210815151222633](images/image-20210815151222633.png)

From the Part View page, if you click on the Add Comments or Attachments button, this will open up the comments editor page:

![image-20210815151534558](images/image-20220321080811742.png)

The simplest way to use this form is to just enter you comment in the Comment Text field and click Save. The Effective Date is prefilled to the current date and time, but you can change it to something else if the comment corresponds to an earlier event and you want it to appear in the correct place in the  [Timeline](#timeline-right-panel).

To add files, you can use the Add files... button or simply drag and drop the files and photos onto the page. Upload multiple files at the same time by selecting or draging them all at once. If you have a tablet or smartphone connected to the same network as PartForge, you can scan the QR code with your camera and follow the instructions on your device to take and upload photos directly from your device.

If you want to send a copy of this comment to one or more PartForge users, enter the name(s) in the Send To field. The email will include a link to the current Page.

When you are done, click Save to see the results saved in the [Timeline](#timeline-right-panel):

![image-20210815152552979](images/image-20210815152552979.png)

When you see thumbnails of photos in the Timeline like this, you can click on them and it opens a large slide show of the photos for detailed inspection. Attachments like .pdf files will appear with the file name that you can click on to open.

### Adding a New Part with a New Serial Number

To add a new part with a new Serial Number, go to the Parts tab by clicking on the Parts link.

![image-20210815143149301](images/image-20210815143149301.png)

Select the type of Part you will be creating by using the dropdown with the "Showing:" label. Then click the New button to the right.

Just like when you are editing a Part, you will be shown an empty input form where you will need to enter the Effective Date. You can use the current time by clicking the Now button.

![image-20210815143909431](images/image-20210815143909431.png)

If a Serial Number has already been assigned to the Part, you need to enter it in the second box. To assign a new unique Serial Number, click the button "get next available" under the input box. This will insert the next available Serial Number.

When you are done entering the data on the form, click the Save New button at the bottom. The only fields that are required to be entered are those with the red asterisk (*). Enter as many fields as you can. You can always return to [edit the Part](#edit-an-existing-part) later.

### Adding a New Procedure to a Part

A Part may have a one or more Procedures associated with it. You can also have multiple Procedures of the same type for a given Part. For example, if you have a test that is done on an assembly, you would create a new Procedure for each time the test is run.

To add a Procedure, click on the Add New Procedure button at the top of the [Timeline](#timeline-right-panel) and select the Procedure from the drop down"

 ![image-20210815160554433](images/image-20210815160554433.png)

This will open a New Procedure form which is like a New Part form:

![image-20210815160840531](images/image-20210815160840531.png)

All Procedures have a field called Disposition. You will need to assign one of the values (Pass, Fail, etc.) to indicate the status of this Procedure. After saving the procedure this way, you will see the new Procedure listed in the Timeline:

![image-20210815161437381](images/image-20210815161437381.png)

If you need to edit the Procedure, you can click on the blue link to open the Procedure page with it's own Edit button:

![image-20210815161921216](images/image-20210815161921216.png)

Once you are done editing, click on the breadcrumb (at the top) or the Serial Number of the Part to return to the Part View page.

#### Procedure Dashboard

Another way to view and add Procedures is from the Procedure Dashboard area on the left side of the page below the [Part Data (left panel)](#part-data-left-panel). In this area, the procedures are organized by type instead of a single [Timeline](#timeline-right-panel). There is Add button here for each procedure type.

![image-20220622074656968](images/image-20220622074656968.png)

### Share a Link to a Part

Click the button Link to Page to open the Link to This Page window:

![image-20210815153208664](images/image-20210815153208664.png)

Use Ctrl-C to copy the link to the clipboard, scan the QR code to navigate your mobile device to this page, or enter a user name or login and a message to email a link to this page.

### Printing or Generating a PDF File

If you need to save a printable version of a Part or Procedure page, you can use the PDF button at top of the Part View page:

![image-20210815150259637](images/image-20210815150259637.png)

You will then be prompted by your browser to open or save the PDF file. PDF files will look something like this:

![image-20210815154234438](images/image-20210815154234438.png)

The QR code that appears in the upper right of the PDF can be used with a smartphone or tablet to go directly to the corresponding page in PartForge.
