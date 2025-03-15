# Guide for Engineering Users and Definition Authors

This guide should be read by an engineer or product developer who is creating or modifying manufacturing and servicing documentation for a product. Before reading this guide, you should be familiar with the [PartForge Overview](1-Partforge-Overview#partforge-overview) and also the [Guide for Technician Users](4-Guide-for-Technician-Users#guide-for-technician-users) that describes the steps required for browsing PartForge and adding and modifying Part and Procedure data.

### Terminology for Authors

* **Part**: This is an item in PartForge with a Serial Number. Parts are listed on the Parts tab and viewed in detail on the [Part View Page](4-Guide-for-Technician-Users#part-view-page). Parts normally represent real-world objects marked with serial number label.
* **Procedure**: This is an item in PartForge that has a Disposition field and is "attached" to one or more Parts. It represents a test, calibration, or other activity performed on or with a Part. A Procedure does not have a Serial Number, but it always has at least one Component field that identifies an associated Part. Procedures are usually found in the [Timeline (right panel)](4-Guide-for-Technician-Users#timeline-right-panel) of the [Part View Page](4-Guide-for-Technician-Users#part-view-page) but are also listed on the Procedures tab.
* **Part and Procedure Definitions**: Definitions are the objects in PartForge that define the fields, layout, name, serialization rules (for Parts), and components for Parts and Procedures. Each Part and Procedure has a dedicated Type Definition field that identifies the specific Definition that it uses. Definitions are list on the Definitions tab and accessible from any Part or Procedure View page using the small Definition button.
* **Data Dictionary**: The Data Dictionary is part of a Part or Procedure Definition and specifies the name, type, and other properties of each data field that will appear in a Part or Procedure.
* **Component**: A Component is any Part reference that appears as one of the fields in a Part or Procedure. This is how linking is done between Procedures and Parts, and Part and other Parts in PartForge.
* **Field Layout**: This is the arrangement of fields, components, and free-form text and graphics that makes up the Part or Procedure edit form or view page. It is created and edited in the Type Definition for the Part or Procedure.
* **User**: Anyone using PartForge is a user, of course, but in this manual, the term User most often means a technician adding and editing Part Instances (Serial Numbers) and Procedure Instances (tests, calibrations, etc).

## The Definition View Page

To view the Definition for a Part or Procedure, you can click the Definition button on the item page or click on the Definitions tab at the top to see a list all definitions.

![image-20210820062500039](images/image-20210820062500039.png)

Any user type can view a Definition, but only an Engineer/Author type user has the added ability to create and edit Definitions.

The Definition View Page has three main section shown below.

![image-20210820064500883](images/image-20210820064500883.png)

#### Definition Versions

At the very top of the Definition Header section is a dropdown that lists all the different versions of this Definition along with how many items there are associated with that particular version:

![image-20210820071043164](images/image-20210820071043164.png)

An important feature of PartForge is that when you edit the layout or alter the Definition of a Part or Procedure, this does not automatically affect any of the historical items in the system. This is because, like editing a Part or Procedure, when you edit a Definition this creates a new version of the Definition. It does not change the existing Definition. All the Parts or Procedures created with the old Definition are still linked to their original Definition. You can see how this linking is done if you browse to one of the older Parts and click the Edit button.

![image-20210820072508013](images/image-20210820072508013.png)

The first field that appears when you edit a Part is the Type Version selector. This is how the Part "knows" what Definition it is linked to. In this example, there's a warning that says that the part is not using the current version. At this point, you can upgrade to the latest definition, or leave it as is. When creating a new Part, the system always forces the current Version, so you don't see this version selector.

#### Definition Drafts

Creating a new version of a definition is a two step process. You first create and save a Draft Version of the Definition based on the most recent version of the Definition. Then you Release the Draft. Releasing the Draft makes it available to users adding and editing Parts and Procedures.

By creating a Draft definition, you have the chance to preview and iterate the design without having someone inadvertently create a new Part or Procedures based on it. You can even create multiple Drafts if you like. When you are satisfied with a Draft Definition and want users to create items based on it, you click the button to Release the Draft. This makes the version available as the current Released Definition ready for users when they create new Parts and Procedures. Only the most recent Released version of the definition is used when new Parts or Procedures are created by the user.

#### Definition Editing Buttons and Controls

The buttons you see at the top of the Definition Header will depend on the status of the Definition and also your assigned user type. Here are some of the buttons you might see. In addition to these descriptions, you can always hover the mouse pointer over a button to find out what it does:

![image-20210822162927725](images/image-20210822162927725.png)



* **Edit**: Duplicate the Released Definition version you are viewing and open it as a Draft for editing.
* **New Draft**: Duplicate the Draft Definition version you are viewing and open it as another Draft for editing.
* **Edit this Draft**: Open the current Draft for editing.
* **Release this Draft**: Change the status of the Draft Definition to Released status.

* **Revert to Draft**: This is visible only if you are currently editing a Definition where there are no items of this type yet. Clicking will revert this "released" definition back to a Draft version so you can edit it without creating a new Version.
* **Copy**: Click this to duplicate the current Part or Procedure Definition to create a new independent Definition with identical fields and layout. (Warning: Think carefully about using this. Often times much better to [add Aliases to your Definition](#part-number-aliases) instead of creating a nearly identical Part Definition which you then have to independently maintain.)
* **Delete**: This deletes the currently select Definition version. This option is only available if there are no Parts or Procedures in the system that use this specific Version of the Definition. You might also see **Delete (blocked)**. This indicates that it is possible to delete this, but it must be reverted to Draft first. It might also mean that an Administrative user need to delete the version because it is too old.
* **Obsolete**: This changes the status of the Part or Procedure Definition (not just this Version of it) to Obsolete. Users will no longer be able to create parts of this type, but existing Parts and Procedures of this type will still be available.
* **Preview**: Open an input form based on the Draft or Released version you are looking at. This shows you what a user would see if they created a new Part and this was the current version.
* **Watch**: Use this button to be able to get notifications when people change this definition or, alternatively, when they add, edit, or delete any Items of this type.
* **PDF**: Create a PDF of this version of the Definition. You can also have it include all the associated Procedures if this is a Part. This PDF is suitable for inclusion in a [Product Data Management system](#how-partforge-and-product-data-management-pdm-systems-coexist) where production form are normally archived in your organization when changes are made to a product. The PDF that is generate contains sufficient information required to replicate the Definition from scratch.
* **List All Items**: Jump to a list of all the Parts (or Procedures) of this type.
* **Upgrade Items**: You see this button when you have selected an old version of the Definition that has a non-zero number of items created using this version. Clicking this will attempt to upgrade all the items to the current version of the Definition. 

![image-20210820065019309](images/image-20210820065019309.png)

The Definition Header section (below the rows of buttons) contains the basic information for this Definition. From this we can see that this is the Definition for a Part (versus Procedure). Also the Part Number and Name are shown along with the format for Serial Number this Part uses. At the bottom is the locator information. The Locator for Definitions works a lot like the [locators for a Part or Procedure](#versions-and-record-locators). In this case we have a Type Version number 15 (locator = "tv/15") that identifies the specific version of this Definition, and a Type Object number 5 (locator = "to/5") that identifies the latest active version of this Definition.

There may be other fields present in the Definition Header that are not shown in this example.  This depends on the type of the Definition (Part or Procedure) and details like the serial number format or if this Part has [Aliases](#part-number-aliases).

#### Field Layout

Below the Definition Header is the panel that shows the layout of the fields for this Definition.

![image-20210822163053443](images/image-20210822163053443.png)

This shows the positions of the fields, as well as the field names and types. This view can also include free-form text and images as well.

#### Linked Procedure and Parts

If this is a Part definition, then at the bottom of the left panel is a list of other Procedures and Parts that are linked to this Part by having it as a Component. You can create such Parts and Procedures directly from here by clicking Add Linked Procedure Definition or Add Linked Part Definition. You can also change the order of the linked Procedures by clicking the Change Procedure Order button. This is useful when you have many types of Procedures for a Part and you want to change their order in the [Add New Procedure Button List](4-Guide-for-Technician-Users#adding-a-new-procedure-to-a-part), as well as other places where all the procedures are presented. If you don't manually set the sort order, they will appear in Alphabetical order.

![image-20220430163611570](images/image-20220430163611570.png)



#### Definition Version History

Right panel of the Definition view shows the version history. This is very similar to the timeline panel on the Part and Procedure pages.

![image-20210822220151299](images/image-20210822220151299.png)

Each block represents a different version of the Definition. Changes from version to version are indicated by red-lined changes (red strikes, green underlines). Select different versions by clicking the radio button (circle) on the left.

## Editing Definitions: Overview

When you create a new Definition by clicking the New Type button from the Definitions tab, or when you edit an existing Definition (Edit button or Edit This Draft button), you open up the Definition editor view.

![image-20210822222019420](images/image-20210822222019420.png)

This editor view is presented as one long form with 4 main sections that are described in the following sections.

## Editing Definitions: Definition Header

![image-20210823065134630](images/image-20210823065134630.png)

This is where you specify if the Definition is for a Part or Procedure. The input options change accordingly. The Part Number must be unique in the system, but the Part Name doesn't have to be unique. If you click Add alias, you can enter additional numbers and names that will refer to this same definition. Aliases are [described below](#part-number-aliases).

For a Part, you also need to specify the Serial Number Type. In this example, this part uses the Simple Prefix type of serial number with the prefix of "XTD" followed by a three digit number. Serial Number Types are [described in more detail below](#serial-number-types).

### Part Number Aliases

When you add an Alias to a Part Definition Header, you can then use the same Definition for multiple Part numbers. This is a powerful alternative to simply duplicating nearly identical Definitions using the Copy button. Here's a Part where we've added an Alias:

![image-20210823071000139](images/image-20210823071000139.png)

If you then save the Definition and use the Preview button, you can see that adding the Alias adds a new dropdown control to the input form that a user sees when they create or edit a new Part:

![image-20210823071238314](images/image-20210823071238314.png)

### Serial Number Types

As described above, you defined the type of serial number using the dropdown in the Definition Header:

![image-20210823081141490](images/image-20210823081141490.png)

Configuring the Serial Number using one of the types, specifies how the user will need to enter numbers and if the [get next available button](4-Guide-for-Technician-Users#adding-a-new-part-with-a-new-serial-number) functionality exists. Regardless of the type of serial number selected, all the serial numbers for a given part type (even with multiple Aliases) must be unique. However, the serialization scheme can be the same (same prefix, format, etc) for different Parts. In this section we describe the three main ways to configure a Serial Number.

#### Simple Prefix

The most common type of serial number consists of a prefix followed by a number. In the Definition Header this is configured like this example:

![image-20210823082215695](images/image-20210823082215695.png)

When a user goes to add a new part, the input box will look like this:

![image-20210823082418424](images/image-20210823082418424.png)

If the user clicks the "get next available" button the system will find the largest Serial Number for Parts of this type, add one to it to give the next available Serial Number as "XTD" followed by a three digit number. Note that the small subcaption "XTD###" is automatically generated to inform the user of the correct format to enter in case they are not using the button to get the next value.

#### Free-form Serial Number

Use this setting if you do not plan to have PartForge automatically assign available Serial Numbers. For example, you might be entering serial numbers that have been assigned by another process or externally by another manufacturer.

![image-20210823212644700](images/image-20210823212644700.png)

If you leave the Serial Number Check RegEx field blank, then users will be able to enter any format of serial number as long as it is not blank.

If you want them to enter serial numbers of a specific format and you want the system to enforce this, then you need to enter a regular expression in the Serial Number Check RegEx field. For a reference source for how to enter such a regular expression, see the on-line documentation for the matching function used by PartForge: https://www.php.net/manual/en/function.preg-match.php. As an example, if you enter the expression `/^ABC([0-9]{3,5})$/`, then the system will only accept serial numbers of the form `ABC###`, `ABC####`, or `ABC#####`. As another example, suppose you want to allow multiple different prefixes such as ABC, ABB, ABX. In this case you would enter the expression  `/^(ABC|ABB|ABX)([0-9]{3,5})$/`.

If the you are using a regular expression for checking the format, you should give a helpful hint about what format is expected in the Serial Number Caption input box. This text appears in small type as a subcaption below the Serial Number on the Part input form.

#### Generalized Serial Number

A Generalized Serial Number lets you both have a complex serial number format and also have PartForge automatically assign new serial numbers. However, this is also the most complex to set up.

![image-20210823220956360](images/image-20210823220956360.png)

What makes this format difficult to setup is that you have to tell PartForge how to parse an input Serial Number to extract the number part of it so that it can be automatically incremented when the user clicks the get next available button. This is done with the Serial Number Parse RegEx field. You also have to tell PartForge how check if the input serial number is in the right format (Serial Number Check RegEx). You also have to tell PartForge how to display the Serial Number once you have the numeric value for the next available number. This is done with the Serial Number Print Format field.

The Serial Number Print Format is based on the sprintf function used internally by PartForge and is described here: https://www.php.net/sprintf. For example, the string `XTD%03d` would convert the number 3 into the string `XTD003`.

The Serial Number Check RegEx field is defined in the same way as with the [Free Form Serial Number](#free-form-serial-number). In the above example (`/^XTD([0-9]{3,5})(G|)$/`) the valid serial numbers that the user could enter for a Part would look like XTD123 or XTD123G. That is, valid serial number starts with an XTD, followed by 3 to 5 numbers, optionally followed by a "G".

The Serial Number Parse RegEx  field instructs PartForge how to take a Serial Number that the user has entered and extract the numeric part of it. it is based on the preg_match function used internally by PartForge and described here: https://www.php.net/manual/en/function.preg-match.php. For example, in the example expression `/^XTD([0-9]{3,5})(G|)$/` the first pair of parentheses indicates the part of the pattern that includes the number part of the serial number.

## Editing Definitions: Data Dictionary

Before you can layout a form for your Part or Procedure, you have to define what data fields will go in your form. This is done in the Data Dictionary section of the Definition editor.

![image-20210824214505482](images/image-20210824214505482.png)

Each field that you define in the Data Dictionary can have a number of properties including a type, a formal name, a caption, and other special properties including allowed range of values, units of measure, and more. Many types have the same properties like name, caption, required, etc. But many property types are unique to certain data types. With the exception of a field's location in the form layout, every detail about a field is defined in the Data Dictionary.

Click the add button at the bottom of the table or click one of the edit buttons to the right to open the Dictionary Entry editor.

![image-20210825074142523](images/image-20210825074142523.png)

To select other types, use the type selector at the top to select the data type for this field. A description of the type is presented at the top of this form. Use this to "shop" for the right data type to use.

Below the Type is the **Name** field. Names for fields are always entered as lower-case words separated by underscores and limited to less than 80 characters. No other characters are allowed. For example if you have a field for power supply voltage, you would use a name like `power_supply_voltage`. This  name is used internally in PartForge for storing and accessing values. If you use the [API for accessing data items](7-Getting-data-out-of-Partforge#the-application-programming-interface-api), or the [PartForgeLink program](6-Getting-data-into-partforge#partforgelink-usage) for importing data, you will always be referring to the field called `power_supply_voltage` in this example.

All field properties have a description below the property name giving a description of how the property works. That blurb is normally the main documentation for that property.

As an example of how these parameters affect the appearance of a data field, here is what the field  `power_supply_voltage` in the above example would look like in the user input form for the Part:

![image-20210825073954523](images/image-20210825073954523.png)

### Some Common Field Dictionary Properties

The first few properties shown in the example above are normally common to all data types.

* **caption**: The Caption is where you are free to give this item a more user-friendly name than the lower-case, underscored one. If you leave the caption field blank, the system will assume you want to auto-generate a Caption by capitalizing each word in the name and replacing the underscores with blanks. In this example, the Caption generated would be "Power Supply Voltage". But if you wanted the user to see something different like "V<sub>PS</sub>" then you could enter `V<sub>PS</sub>` instead. HTML and [special characters](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references) are allowed in Captions.
* **subcaption**: This specifies additional descriptive information that appears below the caption in smaller print that is useful for someone to know what  the field means.
* **editinstructions**: This field is used to include instructions that appear under the input box in the edit form. Unlike the subcaption, this field does *not* show up if you are only viewing a Part. It only shows when you are editing it. So make sure it contains instructions useful for the person inputting the value, but not for someone just viewing the data. This field can contain HTML, including buttons for [advanced techniques like calling an external webserver](6-Getting-data-into-partforge#adding-the-fetch-button-to-your-partforge-definition).
* **required**: Setting this to 1 will tell the user this field is required. It then generates a warning message for the user if they leave it blank. The warning message is followed-up with a question asking the user to Save Anyway?
  ![image-20210827063248156](images/image-20210827063248156.png)
  The reason for allowing the user to continue after a warning is that there is almost always a legitimate reason why a user can't fill out a field. It is much better to collect all the other data in the form than nothing at all, or worse, have a fake value entered for the field. A missing *required* value in the saved data will be hard to missing since it will get a red background and look something like this:
  ![image-20210827064119244](images/image-20210827064119244.png)
* **minimum**: For fields that are numeric, warn the user if they enter a value less than this. Leave it blank if there is no minimum. Like the *required* property, the user can force a value out of range, but the field will be displayed with a red background and error message for all to see.
* **maximum**: Warn if the user enters a value larger than this. Leave it blank if there is no maximum edit checking required.
* **units**: This is the unit of measure or dimensional unit (example: "%" or "inch") for a numeric field. It is optional. It appears in the subcaption when the field is displayed.

There are a number of other properties that depend on the Data Type.

### Dictionary Data Types

The following data types are available in the Dictionary Editor.

* **attachment**: This gives a place to attach documents and photos directly in the form. It presents an Add Attachment button that behaves like the [Add Comment or Attachments](4-Guide-for-Technician-Users#adding-comments-files-and-photos) button in the Time-line.  However instead of placing the comment into the Time-line, it appears in the form labeled with the caption and subcaption. The comment that is entered by the user serves as additional text that appears under the attachments. Photos appear in gallery thumbnails, while files are links. You can use the *minimum* and *maximum* properties to require a certain number of documents to be attached.
* **boolean**: This shows Yes and No Radio buttons in the input form. The user can also leave both buttons unselected to leave the question unanswered (if not required). Since the internal values for Yes and No are 1 and 0, you can use the *minimum* and *maximum* properties to require a Yes or No Answer. For example, if the question you are asking the user should be answer "Yes", then you can set both minimum and maximum properties to 1.
* **calculated**: This data type is automatically calculated from other input fields in  your form. It is not editable directly by the user but is instead  computed automatically from other fields in your Definition using the formula in the *expression* parameter. When entering the expression, enclose the names of other fields in brackets. For example, the  expression `sqrt([myfield1]^2 + [myfield2]^2)` refers to the data  dictionary fields `myfield1` and `myfield2`. Test your expression using the  Preview button after saving your Definition. Here are the allowed functions:  +, -, *, /, ^, %, sin, sinh, arcsin, asin, arcsinh, asinh, cos, cosh, arccos, acos,  arccosh, acosh, tan, tanh, arctan, atan, arctanh, atanh, sqrt, abs, ln,  log, pi, e.
* **component_subfield**: If you have any Components defined, this data type can be used to  represent a field within one of the Components. This provides a  convenient way for the user to edit the fields within one of the  associated Components as if it were part of this record. Changes made  to this field by the user will force a new version of the associated  Component. You must select the Component using the *component_name* property then select the fieldname within that Component using the *component_subfield* property. If the Component you are referencing can be more than one type, then you have to identify which type using the *embedded_in_typeobject_id* property.
* **date**: This data type provides a calendar dropdown for entering a date.
* **datetime**: This data type provides an enhanced calendar/time drop down for enter a full date/time expression.
* **enum**: This data type provides a drop-down selector box where you can select  one item from the dropdown. The *options* list contains the items the  user can select from. Each line represents one choice. The line is in  the form Value=Description. The Value is what is stored in the  database and the Description is what is presented to the user in the list. Here is an example *options* parameter and the resulting input field:
  ![image-20210828155513813](images/image-20210828155513813.png)
* **float**: This data type is used for entering a number. If the *minimum* or *maximum*  properties are entered, the user is warned when values are out of range. A  user can still enter a value out of range as with missing *required* fields, but they will be warned and a red message shown. A *subcaption* is automatically generated that  indicates the allowed input range and units.
* **text**: This data type is used to represent a multiline block of text.
* **varchar**: This data type is used to represent a single line of text. Specify the maximum length of the  input using the *len* property. Leave it blank if no limit. If you set the *unique* property to 1, and you enter a non-blank value, the system will require that this field be unique across all items of this type. You might use this for alternate identifiers like manufacturer serial numbers.

## Editing Definitions: Components

The third section in the Definition Editor is for defining Components.

![image-20210828161143281](images/image-20210828161143281.png)

Components point to other Part Definitions in PartForge. This is the way relationships are defined between different Parts and Procedures. For example, if this Definition describes an assembly made up of other Parts in PartForge, you would add a Component for each one here. If this Definition describes a Procedure, then you add a Component to identify what Part this Procedure should be associated with.

If you click the add button or one of the edit buttons in the right column, the Component Editor opens:

![image-20211114095541576](images/image-20211114095541576.png)

The way you specify a name, caption, subcaption, featured, and required properties are the same as with the [Data Dictionary Editor](#editing-definitions-data-dictionary). The Max Uses property is unique to Components and specifies the maximum number of times a Part can appear as a Component in other Parts. Set it to "0" if you want unlimited uses. Set it to "-1" if you also don't want its use on this part to count against the Max Uses checking on other Parts. This property is only available in Part Definitions so you won't see it if you are editing a Procedure Definition.

The main property that needs to be set in the editor is for Component Type(s). This drop-down list contains all the Part definitions in the system. In the above example, the Definition for "140-234 (HD Camera)" is selected. So when the user adds or edits a Part or Procedure with this Component, they will get a dropdown list for the corresponding input field that contains all the Parts of the type "140-234 (HD Camera)":

![image-20210829132957505](images/image-20210829132957505.png)

An important feature of Components is that you are not limited to selecting a Component of only a single type. You can specify multiple types in the Component Type(s) selector for a single Component. With multiple types defined for a Component, the user will see Serial Numbers for all the specified types in the dropdown. In the Camera example above, you might want to be able to have one of a number of different types of cameras to choose from for the Camera component.

### Using Components to Link Procedures to Parts

As described in the [Technician User Guide](4-Guide-for-Technician-Users#adding-a-new-procedure-to-a-part), a user normally adds a procedure by clicking the Add New Procedure button on the [Part View page](4-Guide-for-Technician-Users#part-view-page):

![image-20210828163223186](images/image-20210828163223186.png)

The way these Procedures show up in this drop-down is by linking the Procedure to the Part, *not* by linking the Part to Procedure. That is, if you want the Procedure "Program and Boot Main Board" to show up in this Part View of "110-100 (Sym 5x Main Controller Board", you edit the Procedure Definition and add a Component of the type "110-100 (Sym 5x Main Controller Board".

If you look at the Definition View for the "Program and Boot Main Board" Procedure in this example, you see the following layout:

![image-20210829135141849](images/image-20210829135141849.png)

The circled component in this Procedure's layout creates the link.

It is also possible to have a Procedure which links to multiple Parts. You do this by adding more than one component to your Procedure Definition. This lets a user add a Procedure from multiple places. This also makes sense where a test involves multiple Parts in PartForge. For example, one of the Components included in your Procedure could be a Part representing a calibrated test fixture required for the test.

## Editing Definitions: Form Layout

### Adding and Arranging Fields in the Layout

At the bottom of the Definition Editor, is the Form Layout Editor.

![image-20210829144204861](images/image-20210829144204861.png)

This is where you define the positions of both Data Dictionary fields and Components for your Part or Procedure. Every field and Component must appear in this layout. Hidden fields are not allowed. Use the add field button at the bottom to insert fields into the grid. Use the buttons on the tiles for editing and moving.

![image-20210829152122318](images/image-20210829152122318.png)

Once you click one of the move buttons, you can drag the tiles around and click the done moving button when finished. You can also make a tile double wide if you need the full width.

### Adding Text and Images to the Form Layout

If you click the "add text & photos block" button at the bottom of the Layout Editor, or one of the "ins text" button in a Tile, this inserts a full width Tile that you can open for editing.

![image-20210829153133630](images/image-20210829153133630.png)

Clicking the edit button to edit:

![image-20210829154223301](images/image-20210829154223301.png)

This editor contains a number of controls for formatting text. You can also insert images using the photo icon in the lower right of the toolbar. If you click the "HTML" icon you can open the HTML view of the contents if needed. Clicking OK will insert the edited content into the Form Layout:

![image-20210829154411836](images/image-20210829154411836.png)

If you save this Definition and preview what the user will see, this part of the form will look like this:

![image-20210829154539833](images/image-20210829154539833.png)

### Adding Procedure Lists to the Form Layout

If you have [linked Procedures](#versions-and-record-locators) associated with this Part, you have the option of showing these in your form layout by using the "add list of procedures" button at the bottom of the Layout Editor, or the "ins proc" button in one of the Tiles. This is a nice way to allow your user to add new Procedures at the same time they are filling out the form, using a logical top-to-bottom workflow. The alternative is that the user would first need to save the Part data, then add procedures using the [Add New Procedure Button](4-Guide-for-Technician-Users#adding-a-new-procedure-to-a-part).

When you click a button to add a procedure list to your Layout, a new editing block is inserted. 

![image-20220622064636764](images/image-20220622064636764.png)

This allows you to select which type of procedure you are inserting and if it is required.  Like with other fields, if you set Is Required to 1, *and* there are no procedures of this type entered for the Part, then your user will see a warning message. Using a Procedure List is the only way to require a user to enter one or more of a procedure. 

When a user is creating a new part that has a Procedure List defined in the Form Layout, they will see an Add button like this:

![image-20220622065625023](images/image-20220622065625023.png)

After creating one or more procedures using the Add button, the new procedures will look like this:

![image-20220622070107240](images/image-20220622070107240.png)

If you have more than one type of procedure, you add them one at a time to your form definition.  For procedure types that you do not include in your form, they will still appear in the [Procedure Dashboard](4-Guide-for-Technician-Users#procedure-dashboard). A Procedure List will appear in either the form (as a Procedure List), or the Procedure Dashboard, but not both.

## Editing Definitions: Saving, Previewing, and Releasing

Once you have finished your Part or Procedure Definition, click Save at the bottom of the Definition Editor. If you have not included all the defined fields and Components in the layout, or there is some other error, you will see a warning message. If you encounter a warning on saving, saying you didn't include one of the fields in your layout, you are given the option to ignore the warning. *Don't do it!* These messages are your friend and will help you avoid difficult-to-debug problems long after you have forgotten you ignored the warning.

After Saving, you are returned to the [Definition View Page](#the-definition-view-page) where you can use the Preview button to check your work.

### Releasing a Draft

At this point, your Definition is not yet active. It is a [Draft Definition](#definition-drafts). Users cannot use it yet. Click the Release This Draft button to make it active. As a Draft, you can also return to editing it with the Edit This Draft button or derive another Draft version using the New Draft button.

After you release your Definition, users can start adding Parts or Procedures of this type. If no parts have been created yet in the system with this version of the Definition, you can edit it by first clicking the Revert to Draft button. Otherwise you need to use the Edit button to create a new Draft.

![image-20210829161142220](images/image-20210829161142220.png)

### Upgrading Items to use New Definitions

If you have created a new version of an existing Definition, you may have a number of items that have already been created with the older version of the Definition. (See [Definition Versions](#definition-versions) above.) You can get a complete list by opening the dropdown at the top of the Definition View page.

![image-20210829161819890](images/image-20210829161819890.png)

The items in this list are all the versions of the Definition and include an item count for each of those versions. In this example, there are 3 items with the original version of this Definition. Here are some of your options:

* You can leave the old items alone. They will continue to appear in the system with original layout and fields they were last saved with. In some ways this is the safest thing to do if you want to preserve historical information. All new items will be created with the "Current" version of the Definition.
* You can upgrade individual items of the old type as describe in the overview of [Definition Versions](#definition-versions). That is, you just upgrade individual items as you need to whenever you are editing them.
* You can upgrade all of a specific version to the latest version. You do this by selecting the old version in the dropdown with the items you want to upgrade, then click the Upgrade Items button that appears. The system will attempt to upgrade all of the items. It may prevent this operation if it detects that inconsistencies might result. If there are only simple additions or alterations to the Definition between the source and target versions of the Definition, this process works well. One reason you might want to do this instead of leaving the old items at the old revisions is if you are analyzing historical data and want to compare all items in a single spreadsheet, for example.

## Versions and Record Locators

The concept of Versions and history is fundamental to PartForge. This is reflected in the way you browse and located objects in PartForge. This section goes a little deeper into how versions are referenced.

Each Part (and also Procedure) has a Record Locator associated with it.

![image-20210819080211082](images/image-20210819080211082.png)

In this example, the Record Locator is "io/22". This is translated as Item Object number 22. If you enter io/22 into the search box, it will take you directly to this page.

Notice also that this sequence appears at the end of the address that you get when you use the Link to Page button:

![image-20210819080711591](images/image-20210819080711591.png)

Below the "io/22" on the Part Page, there is the alternate locator "iv/46". This is the Item *Version* locator. If you enter this string ("iv/46") into the search bar, you will be taken to this specific version of the Part even if it is no longer the most recent version. When you edit the Part, the Item Version number will change, but the Item Object number will stay the same ("io/22" in this case). Normally, you  would use the Item Object number ("io/22") to locate and refer to a Part or Procedure. In fact, if you just enter "22" into a search box, it will assume you mean "io/22".

The easiest way to time-travel to earlier versions on the Part page is to use the [Timeline panel](4-Guide-for-Technician-Users#timeline-right-panel) on the right and click on one of the radio buttons (circles) next to a version entry (wrench icon):

![image-20210819082042713](images/image-20210819082042713.png)

This will show all the field values in the left panel as they existed when this selected version was entered.

## Watching Parts and Procedures

PartForge contains a simple change notification system that lets users of all types get notifications when Parts, Procedures, and their Definitions change. To use this Watch functionality you need to have the email address set for your account from the My Account tab.

When you Watch an item or Definition, you have options to notify you instantly by email and also to send you a daily email summary of all the activity on this Part or Procedure.

![image-20210830075548084](images/image-20210830075548084.png)

Also, any item you are watching will be shown in your personal Watchlist on the [Activity Tab](#activity-tab).

### Watching Definitions and All Part or Procedures of a Type

If you click on the Watch button at the top of [the Definition View Page](#the-definition-view-page), you get the "When something changes" dialog for the Definition.

![image-20210830071459201](images/image-20210830071459201.png)

When you start watching a Definition, you will get notified of any changes to this Definition. If you select the "Also Include Any Item of This Type" option you will get notified anytime anyone adds, edits, or deletes any item of this type.

### Watching a Single Part or Procedure

If you are only interested in monitoring one single instance of a Part or Procedure and not all of them, you can use the Watch button for that item at the top of a [Part or Procedure page](4-Guide-for-Technician-Users#part-view-page). Clicking Watch gives you the "When something changes" dialog for this item.

![image-20210829215346892](images/image-20210829215346892.png)

### Activity Tab

All changes that are made to Parts, Procedures, and Definitions are logged by PartForge and can be viewed in the Activity Tab.

![image-20210830080032712](images/image-20210830080032712.png)

The "Showing:" dropdown at the top of the table allows you to select, your Watchlist changes, all changes, or changes from a specific user.

![image-20210830224552145](images/image-20210830224552145.png)

A handy shortcut for viewing a user's activity is to go to the [User Page](3-System-Administration-and-User-Management#manage-user-settings) for a user and click the Show Activity button. For example, if you are viewing a Part, click a name in the [Timeline panel](4-Guide-for-Technician-Users#timeline-right-panel), then click Show Activity and in two clicks, you will be view that user's activity:

![image-20210830224939244](images/image-20210830224939244.png)

### Manage My Watchlist

Next to the dropdown for "Showing:" in the Activity tab is the Manage My Watchlist button. Clicking the button opens a page which lists all the current Watches that you have set.

![image-20210830225256843](images/image-20210830225256843.png)

This page gives you some limited ability to alter your watchlist by using the Notify Instantly and Notify Daily checkboxes. The main use of this page is to see in one place, all the parts and procedures you are watching.

### My Messages

Back on the Activity tab, if you click on My Messages you get a list of all the comments and page links you have sent or received. A useful feature is the ability to search this list and use the link in the Subject column to navigate directly the corresponding page or comment.

![image-20220321071522580](images/image-20220321071522580.png)

## How PartForge and Product Data Management (PDM) Systems Coexist

PartForge has some obvious overlap with traditional PDM systems.  PDM systems are typically tasked with managing bills of material, drawings, assembly instructions, design change history, and associated change workflows, including defect reporting. PartForge collects, organizes, and communicates the data generated by the manufacturing process. These are distinct functions, but there are still certain things you can do to make it easy for engineers and technicians to easily move back and forth between these systems. Here are some ideas:

* Use exactly the same Part Numbers in your Definitions as you do in your PDM system. Using multiple [Aliases](#part-number-aliases) for a Part can help with this. For example, instead of using a generic Part Number in PartForge like "PUMP" to contain the data for any of 10 different pumps, you can use 10 different Aliases in your Definition that each have the actual Part Number for that type of pump. By doing this, a PartForge user doesn't need to know the details of how the Definitions were setup to locate an item. They just always search for the Part Number.
* Submit Part and Procedure Definitions with your Engineering Changes (ECOs) in the change workflows for your PDM system. The PDF button on the  [Definition View Page](#the-definition-view-page) was designed for this purpose. It generates a PDF of the Definition that contains all the information needed to recreate the Definition. So by including this PDF on an ECO, you maintain a certain amount of synchronization between the systems. One way to ensure  this is done consistently is to add a process to your ECO release cycle to include the current version of this PDF. For example, the PDM administrator could have an account in PartForge and check if a PartForge Definition exists that matches the Part being changed. If so, they can generate the PDF and attach it to the item in the PDM system. This arrangement allows a certain amount of freedom for the engineer to change Definitions without the  burden of a formal release cycle.  But it provides for snap-shotting of the Definitions when a manufacturing change is significant enough to result in a formal change in the PDM system. 
* Manufacturing Assembly Instructions that  are part of your PDM repository should include specific instructions for adding information to corresponding items in PartForge. For example, your assembly instructions might instruct the assembler technician to update Part information, add Procedures, post specific sets of photos, perform QC signoffs in PartForge.
* You can add fields like Job Number and Revision to Part Definitions. Your PDM and manufacturing systems use job numbers and other workflow numbers like defect tracking number. If you have a Job Number field defined, there is a place to have a cross reference. A single Job Number can be used for the manufacturing job number, rework numbers, and even warrantee repair numbers and the  Part moves through its lifecycle. Each time a user handles the Part, they edit the Part page and change the "Job Number" to match the current work being done. This adds a new version and preserves the old Job Number. Even if you don't have a dedicated field, you can also encourage users of PartForge to add comments to a Part's timeline that contain a Job Number instead of using a dedicated field.

## Quality Control (QC) Checks

While there is no special functionality in PartForge for handling QC inspections, a QC signoff can be easily be incorporated by simply having a QC inspector log in to PartForge and add a short "QC Inspected" [comment](4-Guide-for-Technician-Users#adding-comments-files-and-photos) on the Part Page.

A slightly more elaborate type inspection would be to include questions in your Part Definition that must be answered as part of an inspection step. Your QC inspector uses the Edit button to answer the QC questions that are in the Part form. This could be in the form of Yes/No questions (booleans) in a checklist. As with any changes, PartForge automatically time-stamps the changes and keeps track of the person answering these questions.

An even more elaborate version of this would be to have a dedicated QC Inspection Procedure added to the Part. The QC inspector would use the [Add New Procedure](4-Guide-for-Technician-Users#adding-a-new-procedure-to-a-part) dropdown on the Part Page. This could be suitable for more elaborate inspections. This has the benefit of have the built-in disposition field available.

All of these techniques depend on the inspector logging in with their own credentials.
