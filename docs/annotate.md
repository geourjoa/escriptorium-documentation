---
title: Annotation in eScriptorium
summary: About the annotation features in eScriptorium.
authors:
    - Alix Chagué, Floriane Chiffoleau
date: 2023-09-01
---

# Annotation in eScriptorium

!!! Note
    This section details the "Annotation" components, not the "Segmentation" features, which are two different things.

Annotation can be performed at two levels:  

- at image level
- at text level

The different categories that you want to use for annotation are activated and managed from a document's ontology. In the new interface, open the **Ontology** modal with the "Ontology" button of the editor navigation bar: the "Text Annotations" and "Image Annotations" tabs are dedicated to annotations, and the components are managed from the "Components" menu of their tables (see [Annotation components](#annotation-components)).

!!! Note "Legacy interface"
    In the [legacy interface](index.md#two-interfaces), the ontology is a page of the document (also accessible at `{base_url}/document/{doc_id}/ontology`). See in particular in the 3 last items of the page: "Annotations components", "Image Annotations" and "Text Annotations".

![image: screenshot of the Image Annotations tab of the Ontology window](img/annotate/ontology.png "The Ontology window has a Text Annotations tab and an Image Annotations tab.")

## Annotation components

An annotation component is an extra piece of information that can be attached to an annotation, in addition to its category and to its optional comment. For example, for an annotation category "Person", you could create a component "Role" that accepts the values "author", "scribe" and "owner".

A component has two fields:

- **Name**: the name of the component (required)
- **Allowed Values**: a comma-separated list of accepted values for this component. Leave it empty for free input.

To manage components, go to the "Text Annotations" or "Image Annotations" tab of the Ontology modal and click on the **Components** button of an annotation category (it reads "N selected" once components are attached):

- click on **Add New** to create a component: fill the "Name" and "Allowed Values" fields, then click on "Add". The new component is created immediately;
- click on the pencil icon next to a component to open the "Edit Component" window, then click on "Save";
- click on the **X** next to a component to delete it (you are asked to confirm, and this cannot be undone);
- tick the box next to a component to attach it to the annotation category, or untick it to detach it. Click on "Save" in the Ontology modal to keep the change.

Components are shared by all the annotation categories of the document, image and text annotations alike.

!!! Note "Legacy interface"
    In the legacy ontology page, components are listed in their own "Annotations components" section, with a Name and an Allowed Values field per component. Components need to be saved (click "Update") before they can be added to the annotation definitions.

## Image annotations

### Create a new category

To create an new category for image annotation, open the Ontology modal, go to the "Image Annotations" tab, click on "Add New" and fill the new line of the table with the following information:  

- **Name** of the category
- **Button Text** (the abbreviation, 3 letters max)
- **Components**: optionally, the [components](#annotation-components) attached to the category
- **Type**
- **Marker Type**: "Rectangle" or "Polygon", depending on the type of shape you want to draw
- **Color**: leave the default color or change it
- **Comments**: switch the toggle on if you want to able users to comment on the annotations

Then click on "Save".

![image: illustration of the process to create a new category for image annotation](img/annotate/create_image_annotation.gif "Create a new category named 'Titles' for image annotation, in the Ontology window")

Once a new category is created, the value of "Button Text" will be used to create a button in the "Image Annotation" panel in the "Edit" page.  

!!! Note "On the importance of the value of the Button Text (Abbreviation) field"
    The value entered in the Button Text field (called "Abbreviation" in the legacy interface) is very important because if you change this value later, it will equate to [deleting the existing category](#delete-a-category-for-image-annotation) and creating a new one. On the contrary, you can change the value of all the other fields without losing the existing annotations of that category.  

### Draw an annotation on an image

To draw an annotation on an image, go to the "Edit" page and add the "Image Annotation" panel ("Add Panel" button; in the legacy interface, the "Source Image" panel, ++control+2++). Click on the button corresponding to the desired category, then draw the shape on the image. If commenting is allowed, a dialog box will appear with a text field.  

As mentioned above, there is two types of markers (rectangle or polygon) and the method to draw them is different:

- To draw a rectangle, put the mouse on the top left corner of the part to annotate. Click on the mouse while sliding to the bottom right corner and then stop clicking. The rectangle will be created when you release the click button.
- To draw a polygon, click on the mouse from one point around the part to annotate to another not far from it. Then, release the mouse and go to another point, click on the mouse and continue until the polygon is drawn. Once at the last point of the polygon, double click on the mouse to release. The polygon will be created.

![image: illustration of the process to draw an image annotation (rectangle) over a title](img/annotate/use_image_annotation.gif "Draw an annotation (rectangle) over a title, in the Image Annotation panel, after activating the 'TI' button")

![image: illustration of the process to draw an image annotation (polygon) over a title](img/annotate/use_image_annotation_polygon.gif "Draw an annotation (polygon) over a title, in the Image Annotation panel, after activating the 'TI' button")

### Remove an annotation from the image

To remove an annotation from the image, click on it and press the trash-can icon. It is also possible to press ++delete++ after selecting the annotation.

![image: illustration of the process to remove an annotation from an image](img/annotate/remove_image_annotation.gif "Remove an annotation by selecting it and pressing the trash-can button (or the delete key)")

### Delete a category for image annotation

!!! Note
    If you delete an annotation category from a document's ontology, all the annotations corresponding to that category will be removed as well.

To delete an existing category for image annotation, open the Ontology modal, then activate the "X" button at the end of the description of the category, then click on "Save" (in the legacy interface: "Update").  

![image: illustration of the process to delete an existing category for image annotation](img/annotate/delete_image_annotation.gif "Deleting an existing category for image annotation is done from the Ontology window")

## Text annotations

Text annotation is very similar to Image annotation: you can create, remove, modify them from the "Text Annotations" tab of the document's ontology. The table has the same columns (Name, Button Text, Components, Type, Marker Type, Color, Comments), except for the **Marker Type**, which defines how the annotated text is highlighted: "Background Color", "Text Color", "Bold" or "Italic".

To apply a text annotation, add the "Text / Line Ordering" panel from the Edit page (in the legacy interface, the "Text" panel, ++control+5++). Click on the button corresponding to the category of annotation you want to add and then select a portion of text. Click on "OK" to save the annotation.  

![image: illustration of how to apply a text annotation](img/annotate/use_text_annotation.gif "Here, we apply an existing text annotation category, 'CO', by activating its button, selecting the corresponding words in the text, then clicking on 'Ok'")

Removing a text annotation is similar to removing an image annotation: click on the annotation and click on the trash-can icon.

![image: illustration of how to remove a text annotation](img/annotate/remove_text_annotation.gif "To remove a text annotation, click on it and then on the trash-can")

## Exporting text and image annotations

!!! Warning  
    This section needs to be completed.

<!-- We need feedback from users and the SCRIPTA team to complete this section -->