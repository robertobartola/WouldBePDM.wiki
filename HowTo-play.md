## *Main interface*
![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/WouldBePDM_form.jpg)
### **Launch the main interface**
Click the icon «Begin» (Hit Button number 9) 
![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/Main_View.jpg)
![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/Main_magnified.jpg)

Alternatively you can run the macro named «Begin».

Appears the main window
![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/WouldBePDM_form_pallinato.jpg)

The data for the Family / Project / Product / Files are in the xml file («PRJList.xml») - (Area 11)

You should chose the Family, then the Project and the Product. - (Area 1)

In the CAD_File box you can see listed all the CAD files of the selected Product.

You can update (Check out, download) the intere Product (button 2) or the single CAD file (button 3)

To open the selected file click on the CATIA icon (button 4)

To show the attributes of current CATIA file (button 7)

To find the products in which the current CATIA file is involved (button 5)

To open the folder containing the CAD file click button "Open the CAD folder" (button 14), to open the folder containing the xml click button "Open local folder" (button 13)

I'm going to delete the buttons number 9; 10; 12 or replace them with better working tools.

## *Other tools*

### *File Attributes*
![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/files_Attributes.jpg)

This interface is a list of the attributes of each CAD file

![](https://github.com/robertobartola/WouldBePDM/blob/master/Screenshots/Main_magnified.jpg)
### *Export PDF*
Clicking button number 1 from a drawing will generate the PDF of the current drawing naming it like the CATDrawing (please note that if the filename contains dots it can work not currectly).
**_Macroname: "WW_EsportaTutti2DpdfDXF"._**

### *Open current dir*
Click button number 2. **_Macroname: "open_dir.catvbs"._**


### *Update (CheckOut) of current CAD file*
Click button number 3. Please note that all the file will be closed, the checkout will be done, then the files will be opened again. Please be sure not to loose unsaved data. **_Macroname: "SVN Update Active Document_4_0.catvbs"._**

### *Commit (CheckIn) of current CAD file*
Click button number 4. **_Macroname: "SVN Commit Active Document.catvbs"._**

### *Lock/Unlock of current CAD file*
Click button number 7/5. **_Macroname: "SVN Lock Active Document_4_0.catvbs" / "SVN UnLock Active Document_3_0.catvbs"._**

### *Show status of current CAD file*
Click button number 6. **_Macroname: "SVN Status Active Document.catvbs"._**

### *Close all current CAD files*
Click button number 8. Please be sure not to loose unsaved data. **_Macroname: "Close_All.catvbs"._**

### *Open main interface*
Click button number 9. **_Macroname: "Begin"._**

### *Make an excel file containing screenshot of each components*
Click button number 10. **_Macroname: "BomExport.catvba\Start"._**

### *Show files attributes*
Click button number 11. **_Macroname: "Export_attributes_job"._**

___

Please have a look to "About"

Enjoy

Ancona 07/09/2015