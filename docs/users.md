---
title: Being a user in eScriptorium
summary: About user related features in eScriptorium.
authors:
    - Alix Chagué, Hugo Scheithauer, Floriane Chiffoleau
date: 2023-02-13
---

# Being a user in eScriptorium

!!! warning
    The section needs to be completed.

This section details several features related to being a user on the application.

!!! Note "Two interfaces"
    eScriptorium has a new interface (default for new accounts) and a legacy one, which you can choose in your [profile settings](#review-and-edit-your-profile). The menus described here are those of the new interface; differences in the legacy interface are indicated. See [the two interfaces](index.md#two-interfaces).

## Login and Logout

Logging in the application requires a user account, which is associated to several pieces of information:

- Username
- Password
- Email address
- First name and last name

Most pages on eScriptorium are only accessible to logged-in users.

The login page is accessible from any page of the application, in the top-right corner of the navigation bar (or at `{base_url}/login`). A small logging form appears: 

- in "username", type your username (not your email address!), 
- then in "password", type your password.

To log out, open the "Profile" menu of the navigation bar and select "Logout".

!!! Note "Legacy interface"
    In the legacy interface, the menu is the "Hello, {first name}" menu on the top-right corner of the navigation bar.

![image: Illustration of the login and logout processes.](img/users/login_logout.gif "Logging in and out of eScriptorium.")

## Retrieve a lost password or change password

If you lost your password, you can request to receive a link to reset it. On the login page (`{base_url}/login`), click on "Lost password?" before typing the email address associated to your account. You will receive an email containing a link to reset the password.  

If you lost the email address associated to your eScriptorium account, you should get in touch with the administrator of your eScriptorium server.  

You can also change your password directly from the "Profile" menu of the navigation bar: select "Change Password" (also accessible at `{base_url}/password_change/`). Fill the fields and click on "Change my password".

!!! Note "Legacy interface"
    Click on "Hello, {first name}" on the top-right corner of the navigation bar and then on "Change password".

## Review and edit your profile

Each user can access their profile settings from the "Profile" menu of the navigation bar, by selecting "Profile Settings" (`{base_url}/profile/`). The page is broken down into four tabs:  

- `Information`: where the user can change their first and last names, their email address and a few preferences (see below).  
- `API Key`: where the user can see their API Authentication Token (with a button to copy it) and regenerate it. The token can be regenerated but not deleted.
- `Files`: where archives saved during a former [export](export.md) can be accessed. Recent exports are also listed in the [Downloads page](#downloads).
- `Invitations`: where the user can see the status of previously sent [invitations](#invite) (provided that they have the right to send invitations).  

[Teams](collaborate.md#teams) have their own page, "Teams", in the navigation bar.

The "Information" tab contains these preferences:

- "Legacy mode": use the legacy version of the user interface. If unchecked, features that have not yet been ported to the new interface may become unavailable; if checked, newer features may become unavailable.
- "Preferred transcription font": the font used to render transcriptions in the editor, unless a font is set at the document or project level.
- "Download retention days": how many days downloads (exports, archives) are kept on the server before automatic cleanup (30 by default). Set it to 0 to disable the automatic cleanup.

![image: Illustration of the profile page](img/users/review_edit_profile.gif "Browsing the Profile page")

## Task reports

!!! Warning
    The documentation on this feature is not complete.

A user can access information on the tasks they started from the "Tasks" menu of the navigation bar by clicking on "My Tasks" (also accessible at `{base_url}/quotas/`). The corresponding page is composed of two elements:  

- Information on recent hardware usage (Disk, CPU and GPU), which is helpful to get an overall idea of your usage of the server. If your administrator enabled quotas, see [Quotas](predict.md#quotas).
- A list of all the previous tasks, including information about the date and time of execution, its duration, its state, its CPU or GPU cost. Additionally, for each item in the list, it is possible to view a more detailed report by clicking on "Details". This is useful when a task fails.

!!! Note "Legacy interface"
    In the legacy interface, the page is called "Task reports" and is in the "Hello, {first name}" menu.

<!-- todo: collect more information on task reports -->

## Task monitoring

!!! Warning
    The documentation on this feature is not complete.

A user can access the list of all the tasks they started on eScriptorium from the "Tasks" menu of the navigation bar by clicking "Task Monitoring" (called "Tasks monitoring" in the legacy interface; also accessible at `{base_url}/documents/tasks/`). The main purpose of this page is to manage tasks and cancel one or several running tasks at once.

??? Note "Task monitoring for administrators"
    Users with administrator rights can view all the running tasks and have an additional filter available based on usernames.

<!-- todo: collect more information on task monitoring -->

## Downloads

The "My Exports" page, in the "Tasks" menu of the navigation bar (also accessible at `{base_url}/downloads/`), lists the [exports](export.md) and archives you generated, with their type, size, creation date, expiry date and number of downloads, and a "Download" button. Downloads expire after the number of days set in your [profile settings](#review-and-edit-your-profile) (30 by default), and expired items can no longer be downloaded.

!!! Note "Legacy interface"
    In the legacy interface, the page is called "Downloads" and is in the "Hello, {first name}" menu. The "Files" tab of the profile page also lists saved archives.

## Invite  

Not all users are allowed to send invitations. If you have that right, you will see "Invite Users" in the "Profile" menu of the navigation bar, or be able to access `{base_url}/invite/` (called "Invite" in the "Hello, {first name}" menu of the legacy interface).  

The page offers two modes, "Single" and "Bulk":

- **Single**: a form where the recipient's information can be filled in. Only the email address is mandatory, other information are optional.
- **Bulk**: invite several people at once, either by uploading a CSV file with one email address per line, or by pasting email addresses (one per line) in the text area. Duplicates are ignored, and invalid addresses are skipped and reported once the invitations are sent.

In both modes, you can associate the future users to a [Team](collaborate.md#teams) you already belong to, and optionally set an expiry date: the accounts created from these invitations will expire on that date and can no longer be used afterwards.

![Image: Demonstration of inviting a new user to an eScriptorium instance.](img/users/invite.gif "Demonstration of inviting a new user to an eScriptorium instance.")

On the other side, the sign-up form looks like this:

![Image: The recipient's form for signing-up to eScriptorium.](img/users/signup_form.png "The recipient's form for signing-up to eScriptorium.")

## Contact

A "Contact" page (`{base_url}/contact/`) lets you send a message to the instance administrators. Please state your institution or research center if applicable. The form is protected by a captcha.
