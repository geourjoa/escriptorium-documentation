# Tutorial on How to Use the "Align" Functionality in eScriptorium

## Introduction  

The "Align" function in eScriptorium allows you to automatically align a version of the text of your document with the lines within your document. The goal of this function is to speed up the transcription process by providing a somewhat better transcription than what transcription models can do.  
The "Align" method is especially useful when you have other versions of your document like an edition of the same text in antoher manuscript. You should be mindful of the transcription practices in the text you use for your alignment as it would most probably differ from the transcription practices of the model you use or of your project. Yet, it does provide a faster way to get a better first transcription.

!!! Note
    Alignment is only available when the administrator of the instance has enabled it (`TEXT_ALIGNMENT` setting). If you do not see the "Align" button, your instance probably does not offer this feature.

!!! Note "Two interfaces"
    The steps below apply to both the new and the legacy interface, see [Two interfaces](index.md#two-interfaces). The labels quoted below are those of the new interface; the legacy interface uses similar ones, and some defaults differ (see the tables).

## Step-by-step Guide

0. Pre-requisite: images are already segmented
1. On the "Images" page of your document, select the images you would like to align with a transcription.
2. Transcribe the selected images using a transcription model appropriate for your document.
3. Click on the "Align" button (this functionality is not available on every eScriptorium instance).
4. In the "Align" modal window:
    4.1 Select the transcription layer on which to perform alignment: the one you created at step 2.
    4.2 Select your textual witness: the plain text file that you want to use for replacing the automatic transcription (see [Textual witness](#textual-witness)).
    4.3 Choose a name for the new transcription layer produced by the alignment (e.g. "aligned")
    4.4 Click on "Align"
5. Once your alignment is done, go to the transcription page on any of your images and change the transcription layer that is shown to the name used in 4.3 to correct the alignment.

## Textual witness

The textual witness is the reference text the lines are aligned to. It must be a plain text file with the `.txt` extension. In the "Align" window, choose either:

- "Upload New": pick a `.txt` file from your computer;
- "Select Existing": reuse a text file you uploaded previously.

You must provide exactly one witness: either a new file or an existing one.

## Settings

| Setting | What it does | Default |
|---|---|---|
| Transcription | The transcription layer on which to perform the alignment (required). | |
| Layer Name | Name of the new transcription layer produced by the alignment (required). It must differ from the name of the layer you align. Reusing the name of another existing layer **overwrites** that layer: a warning appears when you type such a name. | empty |
| Region Types | Region types to include in the alignment (at least one is required). | all types checked in the legacy interface |
| Use full transcribed document | If checked, the aligner uses all the transcribed pages of the document to find matches. If unchecked, it compares each page to the text separately. | checked in the legacy interface, unchecked in the new interface |
| Merge aligned text with existing transcription | If checked, the aligner reuses the text of the original transcription where alignment could not be performed; if unchecked, those lines are left blank. | unchecked |
| Add hyphens to words broken across lines | If checked, the aligner inserts hyphens when it detects that a word was split across two lines in the witness. | unchecked |

Click on "Show advanced settings" to display the advanced settings:

| Setting | What it does | Default |
|---|---|---|
| Line length threshold | Minimum proportion (0.0 to 1.0) of the aligned line length to the original transcription, below which matches are ignored. At 0.0, all matches are accepted. | 0.8 |
| N-gram | Length (2 to 25) of the token sequences to compare. 25 should work well for at least moderately clean OCR; for very poor OCR, lower it to 3 or 4. | 25 |
| Beam size | Enables beam search (1 to 100). A higher value is slower but more accurate. If both beam size and max offset are left empty, beam search is used with a beam size of 20. | empty |
| Max offset | Enables the max-offset method and disables beam search. Maximum difference in number of characters (20 to 80) between the aligned witness text and the original transcription. | empty |
| Gap | Distance between matching unique n-grams. 600 should work well for clean OCR or for texts whose passages align to different portions of the witness. To force an end-to-end alignment of two documents, increase it to 1,000,000. | 600 |

!!! Note
    "Beam size" and "Max offset" are mutually exclusive: in the new interface, filling one disables the other, and the server rejects a request where both are non-zero.
