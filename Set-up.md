# Set up

Before initial use you must set up an empty basic database (Basic DB) or import and adapt an example Basic DB. 
In the first case, you enter the meta data of the transect. Click on PREPARE INSPECTION and enter at least the transect-No. and the inspectors name. Save this by clicking the save symbol. Changes can be applied at any time later.

To create a species list for the first transect section from scratch click the (+)-Button in the head line of “List of Transect Sections”, enter a name and click SAVE AND EDIT. Use the (+)-Button in the head line of the section editor to add species, each with name and code. When finished click SAVE SECTION.

The codes will be used as an option to sort the list and as a reference to show corresponding butterfly icons. The codes derive from the numbering according to Karsholt/Razowski, as used e.g. in the German Lepiforum (http://www.lepiforum.de). 

    Sect 01
    ----------------------------
    ...
    Pieris napi           07000
    Pieris rapae          06998
    Pieris na./ra.-compl. 07000*
    ...                                (Detail of section list "Sect 01")

The appended *-symbol at code 07000 marks a species group whose code advisably should be the largest code of its members. 

With "Save List" it is stored into the database. This list can be changed or supplemented anytime afterwards.

Once this list is complete, you can copy it for all remaining transect sections (section counting page menu: “Duplicate Section List”) and name each accordingly (e.g.: Sect 02, Sect 03,...).

Alternatively, you can just import an example Basic DB from
https://github.com/wistein/TransektCount/tree/master/transektcount/docs 
out of your smartphone's home directory and edit it suitably.

When you have entered the meta data and created the section lists for all transect sections, the database is ready for export as a "Basic Database". Therefore you find the function "Export as Basic DB" in the menu of the starting page. After that you have a copy of the empty database saved as "Basic Database" (transektcount0.db) within the home directory /sdcard (or /sdcard0, or /storage/emulated/0, it differs between 
smartphone models or Android versions).

The Basic DB does not contain any inspection related data, it will be used as a template for further transect inspections in future. The Basic DB may be modified any time later, e.g. for changes in species lists. All inspection related data will be ignored for an export as Basic DB.

