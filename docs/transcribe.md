---
title: Transcribe with eScriptorium
summary: About transcription features in eScriptorium.
authors:
    - Floriane Chiffoleau, Alix Chagué
date: 2023-03-09
---

# Manual transcription in eScriptorium

!!! Note
    For more information on automatic transcription, see the [prediction](predict.md#predict-the-segmentation) section.

Transcription is a step that comes after [manually](segment.md) or [automatically segmenting](predict.md#predict-the-segmentation) the image. Make sure to review these pages first if necessary.

Manual transcription is usually necessary to produce training materials or when reviewing the result of an automatic transcription. The following section introduces the two panels dedicated to creating or modifying the transcription, as well as some related features.

!!! Note "Two interfaces"
    eScriptorium has a new interface (the default for new accounts) and a legacy one. See [Two interfaces](index.md#two-interfaces). The panels, buttons and key shortcuts described below are those of the **legacy interface**; the paragraphs flagged "New interface" describe how the same tasks are done in the new one.

## Where to find the transcription features

To work on the transcription manually, you need to be on the "Edit" tab of a document dashboard (`{base_url}/document/{document-id}/images/`), which is available:

- by clicking on the "Edit" button once you are in your document dashboard (it will send you to the last edited page of the document),
- or by clicking on the "Edit" button of a page thumbnail, in the Images tab

Two panels allow you to manually modify the transcription:

- the 4th panel, called "Transcription" (++control+4++),
- and the 5th panel, called "Text" (++control+5++).

![image: Screenshot of the Segmentation, Transcription and Text / Line Ordering panels](img/transcribe/transcription_text_panels.png "The Transcription panel (middle) and the Text / Line Ordering panel (right) are for manually editing the transcription")

!!! Tip
    If your transcription project requires using special characters, you can set and use a [virtual keyboard](virtual_keyboard.md).

## Editing with the "Transcription" panel

The "Transcription" panel displays the text in a way that imitates the layout of the document.  

![image: Transcription panel on eScriptorium, next to the Segmentation panel](img/transcribe/transcription_panel.png "Transcription panel on eScriptorium (right), next to the Segmentation panel")  

To start transcribing, click on the line you want to edit (it will be highlighted in the "Image" panel). An input window will appear where you can type the text corresponding to the line image that is displayed.  

Pressing ++enter++ or ++arrow-down++ will record the text and move to the next line. You can also use ++arrow-up++ to go back to the previous line.

![image: Illustration of the transcription edit in the Transcription panel.](img/transcribe/by_hand.gif "Illustration of the transcription edit in the Transcription panel")

You can also modify an existing transcription. The technique is the same as for the manual transcription: you click on the line, modify what is necessary and then press ++enter++. Each modification will be saved in a [history](#transcription-history) listing the user or model responsible for each of them.

![image: Correction of the transcription in the Transcription panel.](img/transcribe/correction.gif "Correction of the transcription in the Transcription panel")

## Editing with the "Text" panel

This panel displays the transcription as a plain succession of text lines, according to the line order visible in the [segmentation](segment.md) panel. Hovering over a line in the "Text" panel will highlight it on the image if the "segmentation" panel is toggled.

![image: Text / Line Ordering panel on eScriptorium](img/transcribe/text_panel.png "Text / Line Ordering panel on eScriptorium")

Transcribing with the text panel is similar to typing in a simple text editor: pressing ++enter++ will make you switch to the next line and you can use ++arrow-up++ and ++arrow-down++ to navigate between the lines.

Clicking outside of the "Text panel" will automatically save your editions: a "Saving" icon will appear above the panel, indicating that it is recording your changes.

![image: Illustration of the transcription edit in the Text panel.](img/transcribe/by_hand_2.gif "Illustration of the transcription edit in the Text panel")

You can also modify an existing transcription. The technique is the same as for the manual transcription: you click on the line, modify what is necessary and then press ++enter++.

![image: Correction of the transcription in the Text panel.](img/transcribe/correction_2.gif "Correction of the transcription in the Text panel")

## Sorting lines

Line ordering is automatically calculated during [segmentation](segment.md).  

When [controlling lines order](segment.md)<!-- todo: add a more precise link to controlling line ordering -->, you may notice that some lines are mixed up. It is possible to manually change the order inside the "Text / Line Ordering" panel, by clicking on the "Line ordering mode" button (hover text), at the top of the panel. In the legacy interface, it is the "Toggle sorting mode" button.  

In Sorting mode, you can select one or several lines at a time before using drag and drop to place them in the rightful place.

![image: Modification of the line order in the segmentation.](img/transcribe/line_order.gif "Modification of the line order in the segmentation")

## Transcription versions

### Manage transcriptions

!!! Note "New interface"
    In the editor, click on the "Transcriptions" button (hover text; the button is labelled "Manage Transcriptions" for screen readers) in the top navigation bar. A "Transcriptions" window lists the layers of the document with their name, creation date and comments. Click on the pencil to edit a layer's name or comments (confirm with the check mark or cancel with the cross), then click on "Save"; the "Save" and "Cancel" buttons only appear once something was changed. The trash button asks for confirmation ("Are you sure you want to delete ...?") before deleting the layer.

![image: Deletion of a transcription layer in the Transcriptions window.](img/transcribe/delete_version.gif "Deleting a transcription layer: click on the trash button of the layer in the Transcriptions window, then confirm")

A document can be associated simultaneously to several versions of transcription. Each version has its own name.  

- There is always a default version, called "manual",
- Predicting a transcription with a model will create a new transcription version named after the model (ex: kraken:demo_model),
- Importing a transcription from an XML file will create a new transcription version named after the name set during [import](import.md) or the default import name, "Zip Import".

!!! Note
    Currently, you cannot manually create a new transcription version.

!!! Warning
    Contrary to transcription, there can only be one version of segmentation in a document (see [here](segment.md)).

To display the list of available transcription versions, click on the drop-down menu in the toolbar of the "Transcription" or "Text / Line Ordering" panel (in the legacy interface, the one in the top-right corner) and choose the version you want to see.

![image: Versions of transcription.](img/transcribe/transcription_version.gif "Versions of transcription")

!!! Note "Legacy interface"
    The following applies to the legacy interface.

To delete a transcription version, click on the "Transcription management" button (blue button with the gear) in the top-right corner. The "Delete" button will delete the chosen version **irrevocably for ALL the images of the document**.

!!! Danger
    Even when a text recognition model is applied to one of the document's page, the new version will be created at document level. This means that, even if the display is at document-part level, the creation or **deletion** of a transcription version will impact all the images of the document.

### Copy a transcription layer

!!! Note "New interface"
    This is only available in the new interface.

You can copy the content of one transcription layer into another one, for the current page only. This is useful, for example, to start correcting an automatic transcription without altering the original.

1. In the editor, display the layer you want to copy in the transcription panel (it is the layer chosen in the layer drop-down menu of the panel).
2. Click on the "Copy layer" button in the toolbar of the panel. Pending edits are saved first, so they are copied too.
3. In the "Copy transcription layer" window, fill the "Copy to" field: select an existing layer in the "Existing Layers" list, or type a new name to create a new layer.
4. Click on "Copy".

If you choose an existing layer, a warning reminds you that all the lines of the page will match the source, empty ones included, and that the old text stays in each line's history. A layer cannot be copied onto itself.

## Transcription history

!!! Note
    In the legacy interface, this is only available in the "Transcription" panel. In the new interface, it is in the line window (see below).

It is possible to keep track of the changes made on a transcription line by line. To do so, you can click on one line from the transcription and select "+Toggle history" with which you can see the changes made.

The "Toggle History" option is only visible when a line was modified more than once. You can only see the history of the modifications applied to one [transcription version](#transcription-versions) at a time.

The parts in red indicate the deleted characters, those in green indicate the added characters. A red character followed by a green character usually means that the former character was replaced with the latter.

![image: History of the transcription.](img/transcribe/toggle_history.gif "History of the transcription")

!!! Note "New interface"
    Click on a line to open the line window. It shows the line image, which you can zoom with the mouse wheel or the "Zoom in", "Zoom out" and "Reset zoom and position" buttons of the window header (double-click on the image to reset the zoom), and, unless the text is vertical, resize by dragging the handle at the bottom of the image ("Reset image height" restores it). Below the input field, two collapsible sections replace the legacy toggles: "Transcription history", which lists the previous states of the line (or "No history to display"), and "Transcription comparison". In the history, each previous state is shown with the user or model responsible for it and the date of the edit; the characters that changed from the previous state are highlighted, and the button at the end of the row loads that state in the input field.

### Compare transcriptions

!!! Note "Legacy interface"
    In the legacy interface, this is only available in the "Transcription" panel.

!!! Note "New interface"
    Open the line window, expand "Transcription comparison", then use the "Select" drop-down menu (it then shows the number of layers selected) to tick the layers to compare, or click "Select All" / "Select None". The text of each selected layer for this line is displayed next to the layer name, the displayed layer being marked "(current)".

It is possible to compare several versions of a transcription.  

- First, choose the base version you want, i.e. the one version others will be compared to. To do so, select it as the displayed version in the Transcription panel.  
- Then, click on the "Transcription management" button in the top-right corner. Choose the versions you want to compare by ticking the checkboxes under "Compare".
- Close the pop-up box, by clicking on the cross or simply by clicking somewhere else on the page.  
- Then, select any line in the "Transcription" pane and click on "+Toggle transcription comparison" to see the difference.  

The parts in red indicate the deleted characters, those in green indicate the added characters. A red character followed by a green character usually means that the former character was replaced with the latter.

![image: Comparison of transcriptions.](img/transcribe/transcription_comparison.gif "Comparison of transcriptions")
