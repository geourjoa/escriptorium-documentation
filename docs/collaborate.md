---
title: Collaborate within eScriptorium
summary: About features related to collaboration in eScriptorium.
authors:
    - Hugo Scheithauer, Alix Chagué
date: 2023-02-24
---

# Collaborate within eScriptorium

eScriptorium allows collaboration between users of the same instance with features such as teams and sharing.

!!! Note "Two interfaces"
    This page describes the new interface (default for new accounts) and points out what differs in the legacy one. See [the two interfaces](index.md#two-interfaces).

## Teams

Users can be grouped inside a team. The main purpose of teams is to facilitate [sharing documents or projects](#share-a-project-or-a-document). Teams are also helpful to identify a group of people working on the same project or coming from the same institution. Users can be part of several teams at a time.  

In the new interface, teams are managed from the "Teams" entry of the navigation bar (`{base_url}/profile/teams/`).

!!! Note "Legacy interface"
    In the legacy interface, teams are managed from the [Profile page](users.md#review-and-edit-your-profile), under the "Teams" tab.

Team management includes:  

- Creating a team,  
- Accepting an invitation to join a team, or leaving a team,  
- Inviting or removing members from a team,  
- Transferring ownership to another member.

Members are not added directly: the owner invites a user (by email address or username) and the invited user must accept the invitation. Pending invitations are listed on the teams page, with an "Accept" link; the invitation is also sent by email. Once accepted, the user is a member of the team.

Only the owner of a team is allowed to add or remove members or to transfer ownership. The owner of a team cannot leave it without first transferring the ownership to another user.

!!! Note "No deleting, no renaming"
    It is currently impossible to delete a team or to rename a team.

!!! Note "One owner per team"
    There can only be one owner at a time.

## Invite a user

In eScriptorium, some users can have the right to invite new users. The invitation rights are not activated for everyone.

You can find more information about inviting new users in the [user-related features walkthrough](users.md#invite) section.

## Share a project or a document

You can share projects and documents with others users of the same eScriptorium instance.

### Share a project

You can share a project you own from the project dashboard (`{base_url}/project/{project_slug}/documents/`): open the "Groups & Users" panel in the sidebar. It lists the groups and users the project is already shared with. **Only the owner of a project can share it.**

Click on "Add Group or User" to open a pop-up box with two elements:

1. "Add Group": a dropdown listing the teams you belong to.
2. "Add User": a field in which you type a username. As you type, eScriptorium suggests the usernames (with first and last names) of users you already collaborate with, excluding those the project is already shared with. You can also enter the username of any other registered user of your instance.

Choose either a group or a user (choosing one clears the other), then click on "Submit".

!!! Note "Legacy interface"
    In the legacy interface, click on the "Share this project" button of the project dashboard. The pop-up box has a field in which you enter a username (there is no auto-completion, so you need to know the username) and tick boxes associated to the members of the teams you are part of. Then click on the "Share" button.

![image: Sharing a project from a project page](img/collaborate/escriptorium_collaborate_share_project.gif "Choosing a team in the Groups & Users panel of a project; the animation stops before submitting.")

!!! Note
    If you enter an incorrect username, the application may still consider that sharing was successful. One way to make sure the project is actually shared to the user you want is to check that they appear in the list of users of the project.

### Share a document

Go to a document you own and that you want to share, and open the "Groups & Users" panel from the sidebar of the document dashboard. The same "Add Group or User" pop-up box as for projects is used.

!!! Note "Legacy interface"
    In the legacy interface, click on the "Description" tab of the document, then on the "Share this document" button.

![image: Sharing a document from the "Description" tab of a document](img/collaborate/escriptorium_collaborate_share_document.gif "Choosing a team in the Groups & Users panel of a document; the animation stops before submitting.")

### Stop sharing a project or a document

In the legacy interface, you can stop sharing a project or a document in the same pop-up box as for sharing: you only need to uncheck tick boxes associated to usernames.

<!-- todo: describe how to stop sharing in the new interface (not found in the v26.10 front code) -->

## Share models  

### Share a model

eScriptorium allows you to share your models with the other users of your eScriptorium instance.

To do so, go to the "Models" page, accessible via the navigation bar (called "My Models" in the legacy interface), or via `{base_url}/models/`.

Click on the "Share model" button. It will open a new URL, `{base_url}/model/{your model's number}/rights/`, where you can choose to share a model to users from the teams you belong to, or to a whole team.

Choose a user or a team from either one of the two dropdown menus, and click on the "Add right" button.

All users or teams you shared the model with are also listed here. Users will have the `User` type, and teams the `Group` type. You also have the name of the user or the team, and the full name or identifier.

!!! Note
    You can only share a model that you own.

![image: Sharing a model from the "My Models" page, with a team](img/collaborate/escriptorium_collaborate_share_model.gif "Sharing a model with a team from the Models page; the animation stops before adding the right.")

### Stop sharing a model

You can stop sharing a model to a specific user or team by clicking on the "Stop sharing" button.
