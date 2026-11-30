---
title: Import data into eScriptorium
summary: About import features in eScriptorium.
authors:
    - Alix Chagué, Hugo Scheithauer, Floriane Chiffoleau
date: 2023-02-13
---

# Import data into eScriptorium

eScriptorium allows users to import data from various types of external resources.

In the new interface, all the imports into a document (images, PDF, IIIF, METS, XML or ZIP) start from the "Import" button of the document's "Images" page (`{base_url}/document/{document-id}/images/`). It opens an "Import Elements" window with one button per import mode: "Images", "PDF", "IIIF", "METS" and "XML / ZIP". Models are imported from the "Models" page, see [below](#import-models).

!!! Note "Legacy interface"
    The instructions below were written for the legacy interface, where the "Import" button opens a drop-down menu ("Images (PDF)", "Images (IIIF)", "Transcriptions (XML)"...) under the drag-and-drop area. See [Two interfaces](index.md#two-interfaces).

## Import images

There are three main ways to import images into eScriptorium (a ZIP file or a METS file can also contain images, see below).

### 1. From the local file system

Go to `{base_url}/document/{document-id}/images/` to access the main dashboard to control images. Click on the "Import" button and keep the "Images" mode selected (only JPEG, PNG and TIFF files are accepted).

Simply load the files using drag-and-drop or click in the box to open the file explorer.  

!!! Note "Legacy interface"
    In the legacy interface, a rectangle defined by a dashed blue border is displayed at the top of the window: drop the files in it or click in it.

![image: Demonstration of importing images from the local file system](img/import/import_local_files.gif "Importing images from the local file system")

!!! Note  
    You must wait until all the images are loaded before refreshing the page!

!!! Tip
    Images are imported following the selection order. If pages order is important to your project, make sure to select the images in the correct order.

### 2. From a PDF

Go to `{base_url}/document/{document-id}/images/` to access the main dashboard to control images. Click on the "**Import**" button, then choose the "**PDF**" mode to load a PDF file and automatically extract the images. (In the legacy interface, the "**Import**" button is located just under the drag-and-drop rectangle and the option is called "**Images (PDF)**".)  

![image: Demonstration of importing images from a PDF](img/import/import_pdf.gif "Importing images from a PDF")

!!! Note
    Only the images are imported. If the PDF contains a text layer corresponding to the transcription, it is not imported.

### 3. From IIIF

!!! Note
    IIIF is an international framework to share images guaranteeing interoperability. For more information, check [iiif.io](https://iiif.io/)

Go to `{base_url}/document/{document-id}/images/` to access the main dashboard to control images. Click on the "**Import**" button, then choose the "**IIIF**" mode, then enter the URI of an IIIF manifest in the "IIIF Manifest URI" field and click on "Upload". (In the legacy interface, the option is called "**Images (IIIF)**".) All the images associated with the manifest are then copied locally, as well as the metadata, which are visible in the "**Description**" tab.

!!! Tip  
    Example URL to try the IIIF import feature: [https://gallica.bnf.fr/iiif/ark:/12148/btv1b53026595r/manifest.json](https://gallica.bnf.fr/iiif/ark:/12148/btv1b53026595r/manifest.json)

![image: Demonstration of importing images from a IIIF server](img/import/import_iiif.gif "Importing images from a IIIF server (the animation uses the manifest of a public IIIF book; the import goes on in the background while the thumbnails appear)")

### 4. From a METS file

A document can also be created from a METS file describing images, segmentation and transcriptions. Click on the "**Import**" button, then choose the "**METS**" mode. You can either:

- "Enter URL": give the URI of a remote METS file ("Remote METS URI");
- "Upload file": upload a single ZIP archive containing a METS file together with the files it describes.

Fill in the "Transcription Name" (the name of the resulting transcription layer) and click on "Upload". If the "Overwrite Existing Segmentation and Transcriptions" box is ticked, the existing regions, lines and bound transcriptions are destroyed before importing.

### 5. From a ZIP file

A ZIP file uploaded in the "**XML / ZIP**" mode (see [below](#import-segmentation-and-transcription)) can contain XML files, but also images: the images it contains are imported as new pages of the document.

## Import models

Segmentation and Transcription models trained with Kraken can be imported from the "Models" page (`{base_url}/models/`), which lists the models accessible to a user. Such models can be trained by the user, shared with them or uploaded by them.  

Click "Upload a model" to open a page where you can:

1. open the file browser to select the desired model file, with the `.mlmodel` or the `.safetensors` extension.
2. give a name to the model (this field is mandatory; it is pre-filled with the name of the file once you select it).

Click "Upload". The model now appears in the models list.

The "Models" page also has two links to the [HTRMoPo](https://htrmopo.inria.fr/) repository of models: "Find a model" opens its catalog, and "Publish a model" opens its upload page.

![image: Demonstration of importing a transcription model](img/import/import_models.gif "Importing a transcription model")

## Import segmentation and transcription

It is possible to import a layout information, with or without transcription, from XML files.

When using this feature, it is not necessary to select the pages which will be affected by the segmentation import: the mapping is automatically calculated based on the image file name and the information contained in the XML files.

Go to `{base_url}/document/{document-id}/images/` to access the main document dashboard. Click on the "**Import**" button, then choose the "**XML / ZIP**" mode. (In the legacy interface, the option is called "**Transcriptions (XML)**".)  

A pop-up allows you to set several actions before starting the import ("Upload"; "Start importing" in the legacy interface):

- Specify a name for the transcription extracted from the XML files ("Transcription Name"). This name will appear in the list of [transcription versions](transcribe.md#transcription-versions) available for the document.  
- Check the "Overwrite Existing Segmentation and Transcriptions" option (called "override" in the legacy interface), which will have the existing segmentation removed and replaced with the imported segmentation. If unchecked, the segmentation imported from XML files will be added to the existing segmentation.
- Select the file to import from the file browser. This file can be either a single ALTO XML or PAGE XML file, or a ZIP file containing several XML files for batch import.

![image: Demonstration of importing a transcription from a series of XML files](img/import/import_xml.gif "Importing segmentation and transcription from XML files")

!!! Warning
    There is a [known bug](https://gitlab.com/scripta/escriptorium/-/issues/752) where if you delete a [transcription version](transcribe.md#transcription-versions) named "A" and try to import a transcription from an XML file naming it "A" as well, then the new transcription version will not be created: you need to use another name.

!!! Tip  
    When importing XML files generated with other tools such as [Transkribus](https://readcoop.eu/transkribus/), it can be useful to run a segmentation task targeting only the [line masks](segment.md) or to pre-process the file with a tool such as [LSS](https://github.com/ponteineptique/lss).[^lss]

[^lss]: Layout Segmentation Simplifier.
