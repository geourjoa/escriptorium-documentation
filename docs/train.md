---
title: Train models with eScriptorium
summary: About training features in eScriptorium.
authors:
    - Alix Chagué
date: 2023-03-09
---

# Training models with eScriptorium

## Training rights

Not every user has the right to train models: it is the "Can train models" permission. It is enforced in the interface and in the [API](api.md).

- If you have it, a "Train Model" button is displayed on a document's "Images" tab (also accessible at `{base_url}/document/{doc_id}/images/`) and a "Training" entry appears in the navigation bar.
- If you don't, neither is visible and you will not be able to start a training task through the API.

![image: the train button is visible when the user has the right to train](img/train/train_rights_yes.png "The train button is visible when the user has the right to train models")

![image: the train button is not visible when the user doesn't have the right to train](img/train/train_rights_no.png "The train button is not visible when the user doesn't have the right to train models")

If you are the administrator of your application you can give this right to a user in the [back-end](administrators.md#back-end) (user permissions, "Can train models"). You can also add it to the default permissions in the "Instance settings", so that every newly created account gets it automatically; existing accounts are not changed. Otherwise, you should simply get in touch with the administrator of the server you are using.

!!! Note "Legacy interface"
    In the legacy interface, the button is simply called "Train" and is also hidden for users who don't have the right.

## Models and formats

<!-- todo: the kraken.re links of this page (ketos, fine tuning, training) predate kraken 7 and must be checked -->

Training relies on [kraken](https://kraken.re) (version 7.1 in this release of eScriptorium). The architecture of the model you train depends on the base model you choose to fine-tune:

- Recognition (transcription) models: the PPOCRv6 architecture is supported, along with the VGSL architecture used by earlier kraken models.
- Segmentation models: the D-FINE architecture is supported, along with kraken's default baseline (blla) architecture.
- Without a base model, kraken's default architecture for the model type is used.

Models trained in eScriptorium are saved as `.safetensors` files. eScriptorium can still import and use older `.mlmodel` files, see [importing a model](import.md#import-models).

## Train a model

!!! Note "Legacy interface"
    The steps below describe the new interface. The [legacy flow](#legacy-training-flow) is described further down.

Training is done from a dedicated "Model Training" page (`{base_url}/training/`), reachable from the "Training" entry of the navigation bar, or from a document's "Images" tab.

### Select the training data

- From a document's "Images" tab, select the images you want to use and click on "Train Model": the page opens with your selection already staged.
- Or open the "Training" page directly and use its two tabs:
    - "Browse": browse your projects and documents and add images to the selection.
    - "Selected Documents and Parts": the list of the images currently staged, grouped by document.

The selection is called a *collection*. A collection can include images from several documents (training data no longer has to come from a single document). In the "Manage Collection" panel you can:

- name the collection (click on its name; unnamed ones are called "Untitled Collection"),
- click on "Save Collection" to save it (an asterisk next to the name means there are unsaved changes),
- reopen a saved collection with "Load Collection:",
- click on "Start New" to begin a new, empty selection.

!!! Warning
    You must save the selection as a collection before you can train. If you start training with unsaved changes, eScriptorium warns you that these changes will not be part of the training data.

### Fill in the training form

In the "Train Model" section at the bottom of the page:

- **Model Type**: "Recognition" or "Segmentation".
- **Model Name**: an explicit name for your new model (required, unless you overwrite an existing model).
- **Base Model (optional)**: choose a model to [fine tune](#fine-tuning), or leave blank to train from scratch. Models are grouped as "Your Models", "Shared Models" and "Public Models".
- **Overwrite existing**: replaces the file of the selected base model instead of creating a new model. It is only possible for models you own.

Then click on "Start Training". A "Training job successfully queued!" message confirms that the task is placed in a queue; it will start soon. When training is finished, you will receive a notification.

![image: filling in the training form to train a text recognizer in eScriptorium](img/train/train_recognizer.gif "Staging the images of a document, then filling in the form to train a text recognizer, here by fine tuning an existing model. The animation stops before the collection is saved: nothing is started.")

![image: filling in the training form to train a segmenter in eScriptorium](img/train/train_segmenter.gif "Choosing the 'Segmentation' model type and naming the new model. The animation stops before the collection is saved: nothing is started.")

!!! Warning
    We do not recommend checking "Overwrite existing" since it will erase the original model.

!!! Tip
    For segmentation, fine tuning [blla.mlmodel](https://github.com/mittagessen/kraken/blob/master/kraken/blla.mlmodel), Kraken's default segmentation model, works better than training a segmentation model from scratch.

### Training data requirements

- To train a transcription model, you need transcriptions ([ground truth](#ground-truth)): lines with an empty transcription are ignored, and training data with no text at all is refused ("Empty Ground Truth data.").
- To train a segmentation model, you need [training data](segment.md) with at least 2 images ("Segmentation training requires at least 2 images.").
- A collection cannot be empty.
- A public model can only be cloned: you can use it as a base model but you can't overwrite it. In general you can't overwrite the file of a model you don't own ("You can't overwrite the existing file of a model you don't own.").
- A model that is already training can't be selected as a base model ("The model is already training.").
- Either give a name to the new model or choose a model to overwrite.

If training finishes without improving on the base model, you receive the warning "Training didn't get better results than base model!" and the base model's file is kept.

## Legacy training flow

!!! Note "Legacy interface"
    In the legacy interface, training starts from the "Images" tab of a single document (all the images and transcriptions must be in the same document), with the "Train" button.

    To train a transcription model:

    - Select the document parts you want to use to train the model,
    - Click on "Train", then select "Recognizer",
    - In the form, select the [transcription version](transcribe.md#transcription-versions), give an explicit name to your new model and/or select an existing model to perform [fine tuning](#fine-tuning),
    - Once the form is filled, click on "Train".

    To train a segmentation model:

    - Select the document parts you want to use to train the model,
    - Click on "Train", then select "Segmenter",
    - In the form, give an explicit name to your new model and/or select an existing model to perform [fine tuning](#fine-tuning),
    - Click on "Train".

    The checkbox "Overwrite the existing model file" erases the original model, so we do not recommend it.

## Training parameters

eScriptorium relies on Kraken's default parameters for training. Such parameters can be found browsing [Kraken's documentation](https://kraken.re/). However, it is important to note that **when [fine tuning](#fine-tuning) a model, Kraken inherits the base model's training parameters**.

If you want to use more advanced training parameters, you should consider using Kraken in command line.  

## Monitoring training

Training can take several hours, you can normally monitor the evolution of a training task using two different approaches.

### Using model listings  

There are two ways to access a list of models:

- in the "My Models" page (also accessible via `{base_url}/models`), all the models belonging to or shared with a user are listed.  
- in a document's "Models" tab, only the models associated with the current document are listed.  

In both of these display, you can see the "Training Status" of a model: either currently training or "done".  

When a model is trained on eScriptorium, you can see the models resulting from each [epoch](#epoch) by clicking on the "Toggle Versions" button. It will display a list of all the epochs along with their [accuracy](#accuracy-and-errors) (and corresponding error count). It is then possible to download each model as an individual file.

eScriptorium follows Kraken's behavior when selecting the best model. It is not always the model with the highest score since the selection is designed to minimize [overfitting](#overfitting).

![image: monitor training tasks from the list of models](img/train/monitor_models_list.gif "The Models page shows the training status of each model. When a model has epoch versions, a 'Toggle versions' button appears in its row to list them.")

### Using task reports

[Task reports](users.md#task-reports) (the "My Tasks" page) provide users with more detailed information on various tasks, including training.  

It displays information about the status of the task (queued, running, finished, crashed, canceled), its execution time and the resources used to complete it (CPU/GPU). You can click on "Details" to get more information on the task.  

![image: Control training task from the task reports](img/train/task_reports.png "The My Tasks page lists your tasks with their state, duration and CPU/GPU cost.")

---

## Vocabulary

Training is one of the tasks for which a basic knowledge in machine learning is useful if not mandatory. We propose to gather a few definitions in this section.

You can also directly read Kraken's documentation to find out more about some of its behaviors.

### Ground Truth

Ground truth is another way to call the training data. Ground Truth is considered to be the most perfect transcription expected from a transcription model and according to the transcription guidelines defined by a project.  

### Epoch

In machine learning, a model iterates over the training dataset several times. Each iteration on the training set is called an epoch. At the end of each epoch, Kraken models assess their performance against a testing set and adjust their learning strategy. To assess the performance of a model, an [accuracy](#accuracy-and-errors) rate is calculated.  

### Fine tuning  

Fine tuning is the act of re-training a model on a new dataset, as opposed to training a model "[from scratch](https://kraken.re/master/ketos.html#from-scratch)" (using only training data).  

You can check [Kraken's documentation on Fine tuning](https://kraken.re/master/ketos.html#fine-tuning) to better understand its default behavior.

### Overfitting

Overfitting is a common problem in machine learning. It designates the fact that a model seems to perform very well when tested on the training and testing data while failing to generalized to other examples. In some ways, it is as if the model learns "by heart" the training examples and becomes incapable to using the knowledge to new lines of text.  

You can find more information on Kraken's ways to handle overfitting [here](https://kraken.re/master/training.html#training).

### Accuracy and Errors

A **Transcription model** accuracy is calculated at character level. It corresponds to the number of correctly recognized characters over the total number of characters to recognize. If a model has an accuracy of 90%, it will correctly recognize 9 characters out of 10.  

The errors are expressed in eScriptorium as the total number of deleted/inserted/substituted characters over the total number of characters recognized by the model. Such a ratio is the basis to compute the [CER](https://towardsdatascience.com/evaluating-ocr-output-quality-with-character-error-rate-cer-and-word-error-rate-wer-853175297510) of a model, also known as "Character Error Rate".  

If a model makes 330 errors out of 3330 characters to recognize, its CER will be equal to $\frac{330}{3330} \times 100$, which is 9.90%.

The CER is inversely proportional to the accuracy: if a model has a character accuracy of 90%, it also has a CER of 10%.

Even though eScriptorium offers a simple accuracy rate for **Segmentation models**, such metric is generally computed at pixel level (via [IoU](https://en.wikipedia.org/wiki/Jaccard_index) for example), which is less meaningful. For this reason, a segmentation model with an accuracy of 60% might still be a rather good model. It is usually necessary to try.  

As stated in [Kraken's best practices for segmentation](https://kraken.re/master/ketos.html#segmentation-model-training):

> - Segmentation models’ performance are difficult to evaluate. Pixel accuracy doesn’t mean much because there are many more pixels that aren’t part of a line or region than just background. Frequency-weighted IoU is good for overall performance, while mean IoU overrepresents rare classes. The best way to evaluate segmentation models is to look at the output on unlabelled data.
> - If you don’t have rare classes you can use a fairly small validation set to make sure everything is converging and just visually validate on unlabelled data.

!!! Note
    Kraken's segmentation models can be used for two distinct tasks: detecting lines and/or detecting regions. The accuracy rate displayed in eScriptorium might not correctly express how well (or bad) the model executes one task or the other.  
