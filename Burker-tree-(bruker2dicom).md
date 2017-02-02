# Bruker tree 

Let's consider one of the following command lines : 

`./bruker2dicom list subjects/`

`./bruker2dicom convert subjects/ pathToDicomOutput/`

The convert and the list options of bruker2dicom can take a path containing one ore more bruker subjects,
a **bruker subject** must contain at least a **subject** file.


***

Example of valid path tree : 

subjects/
* subject1/
 * subject 1/ 2/ 3/ 4/ ...
* subject2/
 * subject 1/ 2/ ...

***

In this example, we have 2 subjects : _subject1_ containing 4 series and _subject2_ containing 2 series.
To be valid, a series must contain at least a **pdata/** directory (containing the reconstructions for the current series).

***

Our subjects/ tree (focused on the first series of _subject1_) : 

subjects/
* subject1/
 * 1/ 
   * pdata/ ...

***

A series can contain one or more reconstructions. 
A reconstruction must contain at least an **id** file.

***

Our subjects/ tree (focused now on the first reconstruction of the first series for the subject _subject1_) : 

subjects/
* subject1/
 * 1/ (_series_)
   * pdata/ 
     * 1/ (_reconstruction_)
       * id ...

***

This tree organization is important in order to get the correct dicom file(s) at the end of the process.

