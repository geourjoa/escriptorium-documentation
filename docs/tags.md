---
title: Document tags in eScriptorium
summary: About using tags on documents in eScriptorium.
authors:
    - Alix Chagué
date: 2023-04-25
---

# Tags on documents

Tags are a useful feature to manage a project and its documents: they allow you to index your documents according to different criteria such as the state of completeness of the transcription task, the type of font, script or language used in them, or any other information you may require. Indeed, when you apply a tag to a document in a project, it becomes possible to filter the documents displayed in the dashboard according to the assigned tags. The following section describes how to use and manage the tags inside your project.

Since you are free to set the labels you want, it is difficult to illustrate all the possible usage of such feature. Here are some examples:

- tagging the script or language used in a document when the project combines several languages, it allows you to filter by language or script;
- tagging the state of a document (for example "to segment", "segmented", "to transcribe", "to review", etc.);
- tagging the team or people in charge of annotating/reviewing a document, it allows them to easily retrieve the document they have to work on;
- tagging a bugged document for a later resolution;
- tagging the state of publication of a document composing a dataset;
- tagging the quality of a document's transcription (ex: "ground truth", "gold", "silver", etc)

!!! Note "Two interfaces"
    eScriptorium has a new interface (the default for new accounts) and a legacy one, see [Two interfaces](index.md#two-interfaces). The sections below describe the **legacy interface** ("Assign Tags", "Manage Tags", side panel); the section "Tags in the new interface" explains how tags work in the new one.

Creating, assigning, un-assigning and removing tags is done on a project dashboard in the legacy interface. From "My projects", simply click on a project's name to access the project's dashboard (equivalent to `{base_url}/project/{project-slug}/documents/`).

## Tags in the new interface

In the new interface, the project page lists the documents of the project in a table with a "Document Tags" column.

- **Create a tag and assign it to a document:** click on "Create New" to create a document, or open an existing document and choose "Edit" in its menu. In the "Create New Document" / "Edit Document" window, the "Tags" field lists the existing tags as checkable labels: tick or untick them to assign or unassign them. To create a tag, type its name in the "Add/search tags" field (typing also filters the list), then click on the "Create a tag" button and pick a color among the proposed ones. The new tag is selected automatically. Click on "Create" or "Save" to apply the assignment to the document.
- **Filter documents by tags:** on the project page, the filter bar ("Filter by:") offers a name search and a "Tags" filter. In "Filter Tags", tick the tags (or "Select All" / "Select None", or use the text field to find a tag), choose the operator "AND" or "OR", and click on "Apply Filter". An "Untagged" checkbox lets you also retrieve the documents without any tag (it is not available with "AND"). Unlike in the legacy interface, the operator can be changed.

!!! Note
    In the new interface, there is no window to rename, recolor or delete an existing tag: those actions are only available in the legacy interface (see below).

## Add a tag to a document

!!! Note "Legacy interface"
    The rest of this page describes the legacy interface.

By default, your project doesn't contain any tag. There are two ways to create and assign new tags: to one document at a time, or to several documents at a time.

To create and assign a tag to a document, click on the "Assign Tags" button in the "Tags" column. A pop-up will appear where you can type the name of a tag and, optionally, change its color. Click on "Save" to save the change. If you are creating a tag for the first time, you might need to refresh the page.

![image: assigning a tag to a document by clicking on the 'Assign tags' on the document row](img/tags/one_tag_to_one_doc.gif "Add one or several tags to a document by clicking on 'Assign tags' on the document row")

To create and assign a tag to several documents at a time, select the documents by checking the boxes on the first column and then click on the "Manage tags" button. It will open a pop-up where you can type the name of a tag to create it. As soon as you click outside of the field, the tag is created. You can change the color before starting to type, or after its creation. Then tick the box on the left of the tag to assign it to the selected documents.

![image: assigning a tag to several documents by clicking on the 'Manage tags'](img/tags/one_tag_to_several_docs.gif "Select several documents, click on 'Manage Tags' and type the name of a new tag; ticking the box next to the tag then assigns it to the selected documents.")

## Filter documents using tags

Tags allow you to have, at once, hints about the state of the documents in your project. It is also very useful to sort your documents thanks to the filter feature.

To filter documents, check the box next to a tag label in the side panel. You can select multiple tags at once, but be aware that only tags with all the selected tags will be retrieved. For example, if you check "French" and "Handwritten" and "To review", it is equivalent to filter with `French AND Handwritten AND To review`, it will not be equivalent to `French OR Handwritten OR To review`. At the moment, it is not possible to modify the operator.

![image: click on the side panel to activate a filter based on one or several tags. The list of documents is automatically updated.'](img/tags/filter_by_tag.gif "Check the box next to a tag on the side panel to activate filtering, it will automatically update the list of documents on display.")

## Change a tag's color or name

When the "Manage Tags" or the "Assign Tags" windows are open, a color is randomly chosen for the future tag. You can change it while you are creating the tag, or after its creation.

A tag's color can be changed in the "Manage Tags" module. This is particularly useful if you find that the contrast between the black text and the color of the tag is not sufficient to ensure its readability. Click on "Manage Tags": the module will show the list of all the tags available for the project. You can edit the text of a label by changing the text in the input field, or change its color by clicking on the colored rectangle next to the label. Clicking outside of the input field will automatically save the change.

![image: clicking on 'Manage Tags' will open a module where you can change the label or the color given to a tag](img/tags/change_tag_color_or_text.gif "'Manage Tags' allow you to change the color of a tag or to change its label")

## Assign or unassign a tag

To unassign a tag from a document, click on "Assign Tags" in the document's row. Then, use the select menu to uncheck the tags to assign one or several existing tag(s) or unassign tags. The modification will only affect the current document.

![image: click on "Assign Tags" to open the corresponding module, then use the select menu to activate or deactivate existing tags for the current document.](img/tags/assign_or_unassign_a_tag.gif "Clicking on 'Assign Tags' opens a module where you can pick existing tags in the select menu, then 'Save'")

## Delete a tag

When a tag is not assigned to any document, it is still available for future assignments. If you want to permanently delete a tag, you can do it in the "Manage Tags" module. You simply need to click on the "trashcan" button, next to the tag. Upon deletion, the tag is automatically unassigned from all the documents it was assigned to.

![image: click on "Manage Tags" to open the corresponding module, then click on the trashcan icon next to a tag to permanently remove it.](img/tags/delete_a_tag.gif "the 'Manage Tags' allows you to permanently delete one or several tag(s)")