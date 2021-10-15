## To compile the program:
<br>
Before loading the files, ensure that you choose a Greek font (Courier New Greek) in VB6. Some string literals are in Greek Language, because M2000 Interpreter has two vocabularies, one Greek and one English.
Also check dpi for screen to be 96. (need that only at IDE)
To run in IDE the language you have to start M2000.Vbp and in a second IDE the Mexe.vbp, or if you have already compiled the M2000.exe (from Mexe.vbp) you can run it.
From IDE Μ2000.dll can run for one client. If you run second you break the program. So you can compile m2000.dll and then can be run for every program you wish to run (each one can run as separate program with own copy of M2000.dll)

Study the Mexe.dll to see how you can use M2000 as Script Language 

From IDE (and without it) this language can also run threads of M2000 code. The thread manager is inside the code (look TaskMaster.cls). Also M2000 has own window, using a simple form from vb6, and all internal controls (all controls use the same ONE control, glis4.ctl, which is an advance listbox. Dialogs like file/folder/image selector, Font, Color and others are all done with this control, and heave a resize by zoom function (and some of them expanded to right also).
The Orange colored Window, has also this glis4, as EditBox with color coding capability (also M2000 code are colored as we type). For all controls (as classes, which uses one only control) there is a class in the repository:
GuiButton.cls, GuiCheckBox, GuiDropDown.cls, GuiEditBox.cls, GuiListBox.cls and GuiM2000.frm.
Forms can be re-sizable, modal with modal on top. These classes sen events to M2000 language.

The code in EditBox in M2000Pad is not M2000, it is VB6, a Bas file. There is a Note1.gsb Page in this wiki, with the code of M2000Pad.

Enjoy Programming

[Image from Linux Ubuntu Studio](https://drive.google.com/file/d/1QM8jGKXDRlYrfTAAIUjhrjVvGuZC4P0PPw/view?usp=sharing)
[Image from Windows 8](https://drive.google.com/file/d/1dqr665YMDDYnxb_9R1dvHNqywexB6F1FUA/view?usp=sharing)

