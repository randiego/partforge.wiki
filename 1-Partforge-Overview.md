# PartForge Overview

## Philosophy Behind PartForge

One of the challenges with manufacturing complex products is the many different assemblies and sub assemblies, each of which is built and tested by different people at different times. Test and calibration data is often scattered around an organization in various databases, file folders, and physical cabinets. Even if test data is readily available for every subcomponent in an assembly, it is often impractical to determine what specific subcomponents have been installed in an assembly without physically disassembling it. It can even be important to know who built or tested a part and when they tested it. Did a new person build an assembly?  Was it calibrated after or before, say, a problem with a test fixture was discovered? These factors makes it difficult for an engineer to diagnose problems in products once they reach an advanced state of assembly. A similar problem occurs with tracing known bad batches of parts to identify final product serial numbers that might need to be serviced in a product recall.

With PartForge, it is possible to view the history of an assembly as it is created, tested, and joined together into higher level assemblies like a social media timeline. Every assembled product has it's unique story. Each assembly step can be tracked and test data can be saved at each level. Changes to parts and assemblies are versioned so that the test data is always associated with the specific configuration of an assembly with which the test was performed. For example, if a defective subcomponent is replaced, this event is recorded in the timeline so there is no confusion about which subcomponent (the old one or new one) was present when, say, a top level assembly is being retested after being serviced.

PartForge also provides a natural repository for organizing and keeping track of all the test and assembly data (Test Data Sheets, Signoff-sheets, QC inspection documents, Manufacturer Calibration data, files, photos, etc) for products that contain many sub-assemblies. Data can be saved in both free-form comments and attachments as well as structured form fields right on the associated [Part View page](4-Guide-for-Technician-Users#part-view-page) for a specific Serial Number. A Serial Number search in PartForge will take you to the page with the relevant data.

Dealing with intentional variations that occur during manufacturing is another challenge. It is quite common for engineers to attempt to solve product issues or try better ways of doing things by reworking or changing parts or tests midstream. With potentially hundreds of sub assemblies and possibly months of time elapsed between when a change was made and when it is tested or reaches a customer, it can be very difficult to figure out cause and effect without a clearly documented history of each assembly. With PartForge, you can find out which assemblies have those special changes and what the results of the tests were. In fact, each instrument that is tracked in PartForge can be thought of as an experiment whose results may tell us what works and what doesn't work.

## Structure of PartForge

As described in the [Guide for Technician Users](4-Guide-for-Technician-Users#parts-and-procedures), PartForge organizes data into Parts and Procedures.

![image-20210806222136516](images/image-20210806222136516.png)

In the simplest case, a Part with a specific Part Number and Serial Number can have multiple Procedure type objects associated with it.

Similarly, a Part can be composed of other Parts.

![image-20210818215006753](images/image-20210818215006753.png)



In practice, the way these associations are done is with a special type of field called a Component. As described earlier, a Procedure (and also Part) page has an input form consisting of a number of fields like Boolean, text fields, dropdown, dates, etc. One of the available data types is a Component. Component fields function as links to other parts. For example, in the case of a Procedure, the Procedure is linked to a specific Part if it has a component field set to the Serial Number of that Part. For a Part, an assembly like Part A (above) would have three Component fields that each form a link to a component Part (B, C, and D). Furthermore, those components can have component fields of their own that specify even deeper components in the assembly like Parts E and F.

Here is how these relationships appear in a [Part View page](4-Guide-for-Technician-Users#part-view-page):

![image-20210819071953864](images/image-20210819071953864.png)

Each Component is shown as a link. If you click one of these links, you are taken to the Part View page for that component. The Used On button in the upper right indicates that the part we are currently viewing is a Component of another Part (XRS001). If you were to edit this Part, the four Component fields would appear as dropdown selectors containing all the available Serial Numbers.

## Versions and History

Keeping track of versions of parts and their history is fundamental to the way PartForge works. By default, when an engineer or technician edits a Part or Procedure in PartForge, they are creating a new version of the  item while preserving all the previous versions. Users are asked to enter the Effective Date when they make a change. The Effective Date ideally corresponds to when the new information became available or when a component was physically added or changed. By following this approach, the Version history of a Part ends up being the same as the actual history of the physical part or assembly.

## Part and Procedure Definitions

Each Part and Procedure type in PartForge has a Definition. A Definition is what defines the fields and the form layout for all the Parts and Procedures and is what defines the relationships between all the objects in your specific organization's PartForge.

Engineering/Author-type users create and maintaining these definitions using a [Definition Editor](5-Guide-for-Engineers-Definition-Authors#editing-definitions-overview) with complete control over serialization rules, data types of elements in the forms, edit checking rules, form layout, free-form text and graphics, and more.

As with other objects in PartForge, the Definitions have versions too. This allows historical Parts and Procedures to preserve their format and appearance even as Definitions evolve. While by default, historical data is never altered by creating new versions of a Definition, an engineer can choose to upgrade old Part and Procedures to the latest Definition in a controlled way using built-in controls.

