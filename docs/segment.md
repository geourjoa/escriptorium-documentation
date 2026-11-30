---
title: Segment with eScriptorium
summary: About segmentation features in eScriptorium.
authors:
    - Hugo Scheithauer, Alix Chagué, Floriane Chiffoleau
date: 2023-10-09
---

# Segment with eScriptorium

This section introduces the **segmentation panel** and some related features. The segmentation panel is [one of the panels available](terminology.md#edition-panels) in the "Edit" tab, once you are in a document (`{base_url}/document/{document-id}/images/`).

The segmentation panel is added with the "Add Panel" button of the editor, then "Segmentation" (up to 3 panels can be open at once).

!!! Note "Legacy interface"
    eScriptorium has [two interfaces](index.md#two-interfaces). In the legacy interface, the segmentation panel is toggled by clicking on the "Segmentation" button at the top of the page (or by pressing ++control+3++). This page describes the new interface, and mentions the differences with the legacy one where they matter.

![image: Adding the segmentation panel in the editor of eScriptorium](img/segment/segmentation_panel.gif "The segmentation panel is added from the editor with Add Panel, then Segmentation")

## Forewords on segmentation

!!! Note "Many names"
    What we refer to with "segmentation" in the following page can also be called many names: zoning, layout analysis, document analysis, optical layout analysis, etc.

Segmentation refers to two parallel processes:

- [at line level](#draw-baselines-or-toplines): precisely detecting the location of lines of text in an image. Each line is called a "segment" and this step is mandatory in eScriptorium for transcribing said lines later. <!-- the segments can also be bounding boxes when they are the old fashion approach --> <!-- remark: I put segment lines before regions because the other one is optional. It makes more sense here to start with what is mandatory. -->

- [at region level](#region-segmentation): extracting and labeling the physical/logical structure of an image by identifying blocks of pixels. Each block is called a "region" or a "zone". The goal is to divide the document into meaningful regions that can be further processed or analyzed. This step is optional for transcription, but can be important for later post-processing tasks.

Additionally, [lines and regions are ordered](#reordering-lines): usually from top to bottom, but indents and multiple columns can cause surprising results.

Regions are useful to logically organize the segments: lines can be [associated to a region](#associate-lines-to-a-regions) (meaning the lines are contained in the region and form a logical/physical group) or they can be "orphan lines". Likewise, regions can be empty, meaning they are not associated with any line. When lines are associated to a region, their reading order is calculated within a group of lines belonging to the same region.

One of the reasons why segmentation, be it at line level or region level, is very powerful for later post-processes is because [each line and region can be "labeled" or "typed"](#using-the-ontology-feature-and-labeling-lines-and-regions). It makes it possible to distinguish between regions identifying a paragraph of text, images, tables, columns, headings, footers, etc.

Segmentation can result [from a prediction](predict.md#predict-the-segmentation), can be performed manually, or can [be imported](import.md#import-segmentation-and-transcription) with the **import** button when you import an XML file directly from the **Images** tab inside a document.

!!! warning "Complete segmentation before transcribing"

    You should make sure that your line segments are correct before moving on to transcribing. Otherwise, you risk having to erase some of your transcription while correcting the segmentation.

## Region segmentation

In the following example, we segmented and labeled the zones that bear a semantic role for our comprehension of the text. We are dealing with a poem, so we drew with eScriptorium bounding boxes around the page number (in blue), the title (in purple), and the stanzas (in green).

However, you could have decided to annotate the layout more precisely. For example, the printed page number on the top right corner could have been annotated too. It is up to you to decide how deep you want to go into the text regions segmentation, depending on your needs.

![image: Illustration of several segmented text regions](img/segment/text_regions_segmentation.png "Several segmented text regions are visualized with eScriptorium interface")

### Segmenting text regions with eScriptorium

!!! note
    We show here how to manually create segments, but it is possible to automatically perform [regions segmentation](predict.md#predict-the-segmentation) with a machine learning model!

You can manually draw bounding boxes inside the Segmentation panel. To do so, switch to **Regions** mode with the Lines / Masks / Regions switch of the panel toolbar, or by pressing ++r++. Then activate the **Add region** tool (++a++).

You can now draw bounding boxes on the image, covering the portion of the image you want to annotate. To draw a rectangle, click on where you want one of the corner and then where you want the opposite corner. You draw green rectangles by default.

!!! Note "Legacy interface"
    In the legacy interface, switch from baseline editing mode to region mode by clicking the **mosaic** button (or pressing ++r++). There is no "Add region" tool: you can draw as soon as you are in region mode.

![image: Drawing bounding boxes in the Segmenting panel of eScriptorium](img/segment/bounding_boxes_drawing.gif "Several bounding boxes are drawn around meaningful text regions.")

You can modify a text region by clicking on it to make it "active". Once active, the region will be displayed with little white squares symbolizing the points (or vertexes) of the polygon. You can click inside the polygon, close to a point and hold and drag your mouse to move the closest point. This allows you to draw the shape you want.

![image: illustration of how to make a region active before changing the location of its vertexes](img/segment/resizing_text_region.gif "Resizing a text region")

You can delete an active region with the **delete** menu of the toolbar (it appears when something is selected), or by pressing ++delete++.

!!! Note "Legacy interface"
    In the legacy interface, the delete buttons are two trashcans: the red one deletes the selected lines/regions, the yellow one deletes the selected points only.

<!--!!! note
    Keep in mind that you can always press ++ctrl+z++ to undo any modification.-->

!!! Tip "More features"
    Several common shortcuts available in vectorial drawing software like GIMP or Adobe Illustrator can be used in the segmentation panel when drawing or modifying regions OR lines. Some of them are described in the "Text line segmentation" section. You should check it out.

!!! tip
    In the legacy interface, all advanced features are described in a help window, just click on **`?`** in the Segmentation panel.  

    You should also check [the shortcut page](shortcuts.md#edition-page-segmentation-panel) in this documentation!

!!! note
    It is possible to create nested text regions or to have several regions overlapping. Note, however that this may cause strange behavior when you want to associate a series of lines to their corresponding regions, and above all that it is not possible to efficiently train a segmentation model to produce overlapping regions: currently kraken segmentation models are not able to assign more than one type to a pixel.

## Text line segmentation

Text line segmentation is a mandatory step in eScriptorium in order to transcribe a document: you cannot have a transcription without first defining the text segment to transcribe.

In eScriptorium, segments are made of two elements:

![image: Illustration of a baseline and its mask](img/segment/baseline.png "Illustration of a baseline and its mask.")

- a **baseline** (here in red), or a **topline**,  which is a defined by at least two points. It is the virtual line on which the text is written, or from which it is hanging.

- a **mask** (here in purple), which is a polygon defined by at least three coordinates points. It delimits the area of pixels containing the text, for a given baseline or topline. It is automatically calculated by eScriptorium.

### Draw baselines or toplines

!!! Note "Switch to lines mode"
    First of all, make sure you are in **Lines** mode (or **Masks** mode) and not in **Regions** mode: use the Lines / Masks / Regions switch of the panel toolbar, or press ++l++ (lines), ++m++ (masks) or ++r++ (regions). Then activate the **Add lines** tool (++a++): clicking on the image now draws lines. With the **select** tool (++s++), clicking on an empty part of the image only clears the selection.

    In the legacy interface, there is no Lines / Masks / Regions switch: make sure the **mosaic** button is blue and not green, and click on it (or press ++r++) to leave the "region mode".

!!! note
    We show here how to manually create segments, but it is possible to automatically perform [text lines segmentation](predict.md#predict-the-segmentation) with a machine learning model!

To segment text lines, do the following:

<!--
remark: I almost don't want to mention it, or as a side information, so that people don't actually do it.

- Click and drag to underline a line of text. It is similar to a freehand drawing mode. It is not recommended, unless you have a specific use case. It is a difficult way to draw the lines and you will create a more complex line than necessary.

![image: Drawing a baseline freehand.](img/segment/baseline_freehand.gif "You can freehand draw baselines on eScriptorium, however it is not recommended.")
-->

- Click on the image where you want the line to start and then click on the image where you want the line to stop. It will create a simple line passing through two points.

![image: Drawing a straight baseline.](img/segment/baseline_straight.gif "You can draw straight baselines.")

- To draw a line with more than two points directly, **right-click** to add each intermediate point while drawing, then left-click to finish the line. Pressing ++escape++ while drawing cancels the line.

- If your text is not straight, you can add more points afterwards by clicking once on the line to make it "active", then by double-clicking, still on the line, where you want the new point to be drawn.

![image: Adding new coordinates points to a baseline.](img/segment/adding_point_baseline.gif "You can add coordinate points on a text line by double-clicking  at the desired location on the baseline.")

- While the line is active, you can move a point with a simple click and drag: it will move the closest point, allowing you to adjust the line to the text.

![image: Moving the points of a baseline.](img/segment/move_point_baseline.gif "You can move a coordinate point with a simple click and drag.")

Other line manipulations include:

- Deleting a point in an active line by clicking on it, then open the **delete** menu and choose "Delete selected points", or press ++ctrl+delete++. Be careful, choosing "Delete all selected lines" or pressing ++delete++ will delete the whole line and not just the active point. (In the legacy interface, these are the yellow and red trashcan buttons.)

![image: Deleting coordinates point on a baseline.](img/segment/delete_point_baseline.gif "You can delete a coordinate point on a baseline by clicking on it, then choosing Delete selected points in the delete menu (or pressing ++ctrl+delete++).")

!!! tip "More dexterity to activate a point"
    Selecting/Activating a point can be difficult (click quite not exactly on it and you start drawing a new segment...). This is why you should know that the lasso technique will make you life easier: make sure your line is active, then hold ++shift++ and click and drag on the image to create a selection rectangle over the squares you want to select. Once active, they will appear in black.  

- Cutting through one or several text lines using the **Cut** tool (++c++). This is particularly helpful for documents with multiple columns. But, you will only be able to draw a straight rectangle so if your image is skewed, it will require more work.

![image: Cutting a text line.](img/segment/scissors.gif "You can cut one or several text lines using the scissors tool (++c++).")

- Inverting the reading direction of a line by selecting it, then clicking on the **reverse selected lines** button or by pressing ++i++ (not available for regions).

- Merging two or more active lines by clicking on the **join selected lines** button or pressing ++j++ (not available for regions).

!!! tip
    All advanced features are described in a help window, just click on **`?`** in the Segmentation panel.

    You should also check [the shortcut page](shortcuts.md#edition-page-segmentation-panel) in this documentation!

### Draw the masks

By default, only the baselines are shown in the "Segmentation" panel: you can display the masks by switching to **Masks** mode (shortcut ++m++), and go back to baselines with **Lines** mode (++l++). Masks appear as more or less complex polygons, sometimes missing the highest or lowest part of the letters, or missing diacritics.

eScriptorium asynchronously calculates the mask associated with each segment. When it is the first time that a line is manually drawn on an image, you have to manually trigger the mask calculation. The reason is to let you finish drawing all the baselines you want before starting a background job. As long as the page has no mask, a **Calculate masks** button (a thumbs up) appears in the toolbar of the panel. Simply click on it to start the calculation.

!!! Note "Legacy interface"
    In the legacy interface, the **mask button** (shortcut ++m++) toggles the display of the masks, and the **thumbs up** button appears at the top of the panel.

![image: Triggering the automatic calculation of masks](img/segment/calculate_masks.gif "You can manually activate the mask calculation by pressing the calculate masks button.")

!!! warning "Don't fix the masks"
    Unless you have a good reason to, it is not recommended to manually modify the masks: it would be a tedious task and the risk of the modifications being overwritten by an automatic mask calculation is too high.

## Reordering lines

As mentioned above, regions and lines are ordered. The reading order of the text lines is calculated automatically as a background task (asynchronously). There are two ways to control the line order:

- You can display the reading order of the lines on the “Segmentation” panel by clicking on the **Line numbering** button or by pressing ++n++.

- You can also use the “Text / Line Ordering” panel where the transcription will appear as a succession of lines. Each line is associated to a number, corresponding to the reading order.

!!! Note "Legacy interface"
    In the legacy interface, the display of the reading order is toggled with the **Toggle ordering display** button or with ++l++, and the text panel is toggled with ++control+5++.

The toolbar of the segmentation panel has a toggle (robot icon) described as "Toggle automatic reordering on line creation/deletion". It is on by default: the reading order is recalculated each time a line is created or deleted. When you switch it off, a **Reorder lines manually** button appears next to it, to recalculate the order whenever you decide to. Switching it off is useful if you have manually fixed the order and do not want to lose your changes while editing lines.

Reading order doesn't affect the transcription task but it will affect how the text is exported. In some cases the reading order is crucial so you will want to control and correct it, while in other cases it is not important or not necessary.

!!! warning "Fix reading order last"
    It is possible to fix the reading order at any time, before or after running the transcription task, but in general, it is recommended to do it only after you are done fixing the regions and the lines because in some versions of the software, creating, deleting or modifying a line will start an automatic recalculation of the reading order : you don't want to work for nothing.

Manually modifying the reading order is done in the "Text / Line Ordering" panel (where, after the transcription, reading order problems would be the most visible). Click on “Toggle sorting mode”: now a simple drag and drop is enough to carry out the modifications.

![image: Line reordering](img/segment/line_order.gif "You can reorder text lines in eScriptorium.")

## Associate lines to a regions

To associate a series of lines to a region, you must have drawn at least one region and a line and the line must be, for the most part at least, located inside the region.

In line segmentation mode, select one or several lines and click on the **link selected lines to the background region**, or press ++y++. You can do it for all the lines at once even if you have drawn several regions: the lines will be associated to the regions containing them.

If no region is drawn behind a segment, it will remain an orphan line.

You can revert this step by selecting lines and clicking on **Unlink selected lines from their regions**, or pressing ++u++.

<!-- todo: add illustration -->

## Using the Ontology feature and labeling lines and regions

Labeling lines and regions allows you to associate types to them. Labeling is handle at two levels:

- defining the ontology (the terms available to type the line and regions), which is done outside of the Segmentation panel.

- typing the lines and regions, which is done in the Segmentation panel.

### Define the ontology

In the new interface, the ontology is edited in the **Ontology** modal, opened with the "Ontology" button of the editor navigation bar. It has five tabs: Region Types, Line Types, Part Types, Text Annotations and Image Annotations. In the legacy interface, the ontology is one of the tabs you can access when you are working in a document (also accessible via `{base_url}/document/{document-id}/ontology/`), where region types and lines types are defined in different sections of the form.

![image: Ontology tab](img/segment/ontology_tab.png "Illustration of the ontology tab.")

By default, new eScriptorium documents are created with the following types:

Region types:

- DamageZone
- DigitizationArtefactZone
- DropCapitalZone
- GraphicZone
- MainZone
- MarginTextZone
- MusicZone
- NumberingZone
- QuireMarksZone
- RunningTitleZone
- SealZone
- StampZone
- TableZone
- TitlePageZone

Line types:

- DefaultLine
- DropCapitalLine
- HeadingLine
- InterlinearLine
- MusicLine

These names follow the [SegmOnto vocabulary](https://segmonto.github.io/). Documents created before this default ontology was introduced keep the types they already had.

You can use them or deactivate them to use your own. In the Ontology modal, the default types are listed under "Default Region Types" / "Default Line Types": simply check or uncheck the box next to a type to activate/deactivate it. Remember to click on the "Save" button to save the changes (the legacy form uses an "Update" button instead).

![image: Deactivating default text regions](img/segment/default_text_regions.gif "Modifying the text region ontology by deactivating default region types.")

!!! note "More region/line types"
    When you import the segmentation/transcription [from XML files](import.md#import-segmentation-and-transcription), new region and line types are created automatically to match the ontology used in the imported documents.

To create your own types, click on the **Add New** button under "Custom Region Types" (or "Custom Line Types"), then write the name of the new type. Again, remember to click on the "Save" button to save the changes. In the legacy interface, write the desired name in the dedicated field and click on the **`+`** button, then on "Update".

![image: Creating a custom ontology](img/segment/create_text_regions_ontology.gif "Adding region types to the text region ontology.")

### Part types

The "Part Types" tab of the Ontology modal works in the same way as the region and line types: it defines the types that can be given to the elements (pages or images) of the document. Part types have no colour.

### Import and export an ontology

In the legacy interface, the Ontology page has **Import** and **Export** buttons at the top right. Export downloads the ontology of the document, and Import loads an ontology file into the document (the import form is titled "Import an ontology in this document"). These buttons are not part of the new interface's Ontology modal: switch to the legacy interface to use them.

!!! Tip "Use SegmOnto"
    Efforts to homogenize the names of custom regions have lead to the creation of the [SegmOnto vocabulary](https://segmonto.github.io/). On top of making your data compatible with others', it will help you decide faster what types are commonly used for regions and lines.

### Typing lines and regions

Back to the segmentation panel: you can add a label to a region or a line by clicking on them and then by clicking on the **Change type** button of the toolbar, or by pressing ++t++. A dropdown menu should appear with the types of the ontology, each followed by a number: press that number to choose the type. Remember to switch to Regions mode to assign types to regions!

![image: Labeling a text region ](img/segment/labeling_text_regions.gif "We click on a text region and label it with a label from the text region ontology.")

!!! tip
    You can change the color of a region type or of a line type in the **Color** column of the Ontology modal (Region Types and Line Types tabs). In the legacy interface, use the **Editor settings** button (cogs icon) in the header of the segmentation panel, which has colour pickers for baselines, line direction hints (by type) and regions (by type).
