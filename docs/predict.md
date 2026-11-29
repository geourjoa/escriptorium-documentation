---
title: Predict with eScriptorium
summary: About prediction features in eScriptorium.
authors:
    - Floriane Chiffoleau, Alix Chagué
date: 2023-04-18
---

# Predict with eScriptorium

Prediction is a central task when using automatic transcription: it refers to the act of using a model to generate (or predict) a layout recognition or a text recognition using an [image](import.md#import-images) and a segmentation or a transcription model.

Prediction tasks fall within several categories:

- segment: detect the layout of the document and generate coordinates or baseline and regions
- recognize: for each detected segment, generate a text
- align: match an existing transcription to the detected lines, see [Align](align.md)
<!-- todo: when it is available/stable, include detection of line order -->

They are all started from the "Images" tab, inside a document's dashboard (generally under a URL such as `{base_url}/document/{document-id}/images/`).

!!! Note "Two interfaces"
    eScriptorium has a new interface (the default for new accounts) and a legacy one. This page describes the new interface and points out what differs in the legacy one. See [the two interfaces](index.md#two-interfaces) for how to switch.

## Obtaining a model

There are multiple ways to obtain a model:

- [training a model](train.md) using the application;
- have another user of the application [share](collaborate.md#share-a-model) a model with you;
- [importing a model](import.md#import-models) in the application

On top of importing models after training via the command line and [kraken](https://kraken.re), you can find such models online (in particular in the the [Zenodo community](https://zenodo.org/communities/ocr_models/) dedicated to Kraken models), or have someone send it to you has a `.mlmodel` file.

## Predict the segmentation

In the "Images" tab, select the image(s) you would like to see segmented by ticking the checkbox(es) in the top-left corner of the image thumbnail. Then, click on the "Segment" button, at the right of the page. A pop-up box titled "Segment" will appear, which will give you the possibility to configure the segmentation you want for your images:

- **Model**: the segmentation model to use. Models are grouped as "Default Segmentation Model", "Your Models", "Shared Models" and "Public Models" (a group only appears if it contains models). Segmentation models can be based on different architectures, including the D-FINE architecture; you pick them the same way.
- **Include**: tick "Lines" and/or "Regions" to choose what level of segmentation is carried out. At least one must be ticked.
- **Text Direction**: the reading direction of the lines.
    - Horizontal Left to Right
    - Horizontal Right to Left
    - Vertical Left to Right
    - Vertical Right to Left
- **Overwrite Existing Segmentation and Transcriptions**: use it when the document has already been segmented and you apply a new prediction. By ticking the checkbox, you choose to erase the existing segmentation and the transcriptions attached to it.

!!! warning
    In the new interface, the overwrite checkbox is unticked by default. If you leave it unticked, you might end up with several layers of zones or lines identical to each other.

!!! Note "Legacy interface"
    In the legacy interface, the pop-up box has three dropdown menus and a checkbox:

    - the segmentation model;
    - the level of segmentation: "Line and Regions" (zones, baselines and polygons), "Line Baselines and Masks" (baselines and polygons, no zone), "Only line Masks" (no model needed: recalculates the polygons of the baselines already present) and "Regions" (zones only, existing baselines and polygons are kept);
    - the reading direction: Horizontal l2r, Horizontal r2l, Vertical l2r, Vertical r2l;
    - the "Override" checkbox, which erases the existing segmentation and transcriptions. **In the legacy interface it is ticked by default**, so be careful to untick it if you don't want to erase the existing segmentation.

<!-- note: consider adding an illustration of what each mode mean -->

After you finish setting the segmentation, click on "Segment". If a segmentation is already in progress for one of the selected images, the button is disabled until it is finished. The process is signaled by the blinking yellow buttons appearing on the image thumbnail. These buttons can be used to stop the prediction, image by image. When the prediction task is finished on an image, the yellow box disappears from the thumbnail and a pop-up message appears in the top-right corner.

<!-- unnecessary precision + too focused on the current display
!!! Note
    As the segmentation is done page by page, the green message will appear as soon as the first image chosen is segmented. Then, if you have more than one image segmented, a number in parenthesis will appear next to the "Segmentation done!" message and every time a new segmentation is finished, the number will go up, until all of the selected images has been segmented.
-->

![image: Prediction of the segmentation.](img/predict/predict_segmentation.gif "Prediction of the segmentation")

## Predict the transcription

In the "Images" tab, select the image(s) you would like to transcribe by ticking the checkbox(es) in the top-left corner of the image thumbnail. Then, click on the "Transcribe" button. A pop-up box will appear, with two fields:

- **Model**: the recognition model to apply, grouped as "Your Models", "Shared Models" and "Public Models".
- **Layer Name**: the [transcription layer](transcribe.md#transcription-versions) that will receive the text. Select an existing layer or type a new name to create one.

Both fields are required. Check the accuracy of the segmentation before transcribing.

!!! Note "Legacy interface"
    In the legacy interface, the pop-up box only asks you to choose the model to apply.

Then, clicking on "Transcribe"  will start the transcription task. Its execution is signaled by the blinking yellow buttons appearing on the image thumbnail. These buttons can be used to stop the prediction, image by image. When the prediction task is finished on an image, the yellow box disappears from the thumbnail and a pop-up message appears in the top-right corner.

<!-- unnecessary precision + too focused on the current display
!!! Note
    As the transcription is done page by page, the green message will appear as soon as the first image chosen is transcribed. Then, if you have more than one image transcribed, a number in parenthesis will appear next to the "Transcription done!" message and every time a new transcription is finished, the number will go up, until all of the selected images has been transcribed.
-->

![image: Prediction of the transcription.](img/predict/predict_transcription.gif "Prediction of the transcription")

## Task reports and task monitoring

### Task usage

<!-- redundant with Task reports in walkthrough_users, might be difficult to maintain -->
In the new interface, the "Tasks" entry of the navigation bar opens a menu with three pages: "My Tasks" (usage and reports on your tasks, also reachable via `{base_url}/quotas/`), "My Exports" (your [downloads](users.md#downloads), at `{base_url}/downloads/`) and "Task Monitoring" (see below).

!!! Note "Legacy interface"
    In the legacy interface, click on "Hello, {first name}" in the navbar and select "Task reports", "Tasks monitoring" or "Downloads".

![image: How to go to task reports from the "Images" tab.](img/predict/go_to_task_reports.gif 'How to go to task reports from the "Images" tab')

The "My Tasks" page displays information on:

- the disk, CPU and GPU usage of your account.
- the tasks associated to your account (such as segmentation, transcription, training, etc.), including the dates and times of the start and end of the task, duration, state (finished, canceled, etc.), the CPU and GPU usage, as well as some extra "Details".

![image: Task reports.](img/predict/task_reports.png "Task reports")

![image: Details on a task report.](img/predict/task_report_details.png "Details on a task report")

#### Quotas

Administrators can enable quotas on an instance (they are disabled by default). When quotas are enabled, the administrator sets limits for:

- disk storage (in MB),
- CPU minutes, counted over the last 7 days,
- GPU minutes, counted over the last 7 days.

Limits can also be set per user. When a limit is reached, new tasks are refused with one of these messages: "You don't have any CPU minutes left.", "You don't have any GPU minutes left." or "You don't have any disk storage left." (CPU minutes are checked for prediction and alignment tasks; training also checks GPU minutes and disk storage, and imports check disk storage). Since CPU and GPU usage only counts the last 7 days, you can run tasks again once older tasks fall out of that window. Contact your administrator if you need higher limits.

### Task monitoring

<!-- redundant with Task monitoring in walkthrough_users, might be difficult to maintain -->
You can reach a page displaying information on ongoing tasks by clicking on "Tasks" in the navigation bar and selecting "Task Monitoring" (also reachable via `{base_url}/documents/tasks/`).

![image: How to go to task monitoring from the "Images" tab.](img/predict/go_to_task_monitoring.gif 'How to go to task monitoring from the "Images" tab')

The "Task monitoring" page allows you to observe all the tasks that were associated to your profile, with information on the name of the task, the user who started it, statistics about how much was done and in what state, a timeline of it and the possibility to do some action on it. It is also possible to filter the results by document or by the state of the task (All, Queued, Running, Crashed, Finished, Canceled).

![image: Task monitoring.](img/predict/task_monitoring.png "Task monitoring")