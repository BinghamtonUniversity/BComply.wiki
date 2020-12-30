## Overview

A module is a collection of training materials delivered in some encapsulated format.  The most common type of module is "Articulate => Tincan", but other formats are supported as well (and will be supported in the future.  Modules are generally standalone, though capability for grouping multiple modules into a course may exist in the future.

Modules may be versioned (see versions below) to allow for updates and historical archives of previous modules, without impacting current or future version of that module.  For example, with regard to annual compliance training, it would be common to see a singular module with versions for 2018, 2019, 2020, etc. This is an alternative to having multiple copies of the same module. Note that there can only be ONE current version of any given module at any point in time, and that users may only ever be assigned to the current version.

Additionally, it is possible for modules to be made private or public, such that end users may browse and enroll in a particular module without being specifically assigned by an administrator.  This option can be turned on or off on a per module basis. 


## Table of Contents
- [Create New Module](#create-new-module)
    + [Public?](#public-)
    + [Allow After Due ?](#allow-after-due--)
    + [Name](#name)
    + [Description Name](#description-name)
    + [Owner](#owner)
    + [Reminders before due date](#reminders-before-due-date)
    + [Reminders After the Due Date(Visible if 'Allow After Due' is true) -](#reminders-after-the-due-date-visible-if--allow-after-due--is-true---)
    + [Templates](#email-templates)
      - [Assignment Notification Template](#assignment-notification-template)
      - [Assignment Reminder Template](#assignment-reminder-template)
      - [Assignment Past Due Reminder Template](#assignment-past-due-reminder-template)
      - [Assignment Completion Template](#assignment-completion-template)
      - [Completion Certificate Template](#completion-certificate)
- [Update Module](#update-module)
- [Manage Versions](#manage-versions)
  * [Creating New Version](#creating-new-version)
  * [Modify Module Version](#modify-module-version)
  * [Upload Module](#upload-module)
  * [Make Current](#make-current)
- [Manage Assignments](#manage-assignments)
- [Delete Modules](#delete-modules)

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Modules/Module%20Edit.png">

### Create New Module 

##### Public?

Determine if the module is publicly accessible

Allows regular authorized users whose do not have any administrator privileges to see this module in the Shop Course page.

In shop courses page, users can assign public modules to themselves if they would like. 

When a user assigns a module to themselves, they will be assigned to the current version of the module. If the current version doesn't exist then assignment won't be completed.

##### Allow After Due ?

If this is selected, you can let users to access the module after the set due date. You can also set overdue reminders.

##### Name 

To name your module appropriately for your usage/ training purposes, please use this field

##### Description Name 

To describe your module in a more detailed way, please use this field. Filling this field in a detailed way will give more information about this module that is going to help the user of this module to better understanding.

If this module is public, regular(non-admin) users will also be able to see the description in the "Shop Course" page. More detailed explanation might also interest regular users.

##### Owner 

Module owner has an overall administrator privileges for the module, such as updating the module, versioning the module, assigning to a group of users or a user, reporting, and deleting the module. 

Please select a trusted user to as the module owner since the owner will have all of the privileges to this module 

##### Reminders before due date 

 By selecting the given numbers, you will be able to let assigned users to know that their due date is close.

Numbers in the list stand for the days before the due date. E.g: If due date is 30 days from now and you selected 30 days, user will be notified(by email) today saying that they have 30 days before completing the assignment. 

**Please note that during the remaining day calculation, the time(hours, minutes, seconds) also is included. Such as, if you select 30 days from now but 1 hour earlier than your current time, it is going to be calculated as 29 days instead of 30 days. Every 24 hours is treated as 1 day.

##### Reminders After the Due Date(Visible if 'Allow After Due' is true) - 

By selecting the given reminder numbers, you will be able to let assigned users to know that they missed their due dates.

Numbers in the list stand for the days after the due date. E.g: If due date is 30 days ago and you selected 30 days, user will be notified(by email) today saying that they missed their due date by 30 days or etc.

**Please note that during the remaining day calculation, the time(hours, minutes, seconds) also is included. Such as, if you select 30 days from now but 1 hour earlier than your current time, it is going to be calculated as 29 days instead of 30 days. Every 24 hours is treated as 1 day.

##### Email Templates

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Modules/Module%20Email%20Templates.png">

###### Assignment Notification Template

This section is used for the email templates sent when a user is assigned to an assignment. The template you put in this section will be sent to the users to let them know that they have an assignment and can access the assignment using the link. If this part is left blank, then the default email will be sent.

Default email:

```
Hello Ali Tanriverdi
You are assigned to Test Module
Due date: 02/22/2020
Access to Assignment: Test Module
```

The Following code can produce the email above:

```html
<h3> Hello {{user.first_name}} {{user.last_name}}</h3>
<br>
<p style='font-size:16px;'>You are assigned to {{module.name}}</p>
<br>
<p style='font-size:16px;'>Due Date: {{module.due_date}}</p>
<br>
<p style='font-size:16px;'>Access to Assignment: 
<a href='{{link}}'>{{module.name}}</a>
</p>
```

Usage of Variables:

```
{{user.first_name}} -> First name of the user
{{user.last_name}} -> Last name of the user
{{module.name}} -> Name of the current module
{{module.due_date}} -> Module Due Date
{{link}} -> Link to Assignment
```

###### Assignment Reminder Template

This section is used for the email templates sent for the assignment reminders. The template you put in this section will be sent to the users to remind them that they have (selected) number of days to complete the assignment. If this part is left blank, then the default email will be sent.

Default email:

```
Hello Ali Tanriverdi
Your assignment Test Module has a due date soon: 
Due date 01/23/20 
Assignment Link: Test Module
```

The Following code can produce the email above:

```html
<div class='container'>
<h3> Hello {{user.first_name}} {{user.last_name}}<h3>
<br>
<p style='font-size:16px;'>Your assignment {{module.name}} has a due date soon:
<br>
Due date {{module.due_date}}
<br>
Assignment Link: 
<a href='{{link}}'>{{module.name}}</a>
</p>
</div>
```

Usage of Variables:

```
{{user.first_name}}-> First name of the user
{{user.last_name}} -> Last name of the user
{{module.name}} -> Name of the current module
{{module.due_date}} -> Due date selected for the assignment
{{link}}-> Link to the assignment
```

###### Assignment Past Due Reminder Template

This section is used for the email templates sent for the missed assignments. The template you put in this section will be sent to the users to remind them that they missed to complete the assignment before the due date. If this part is left blank, then the default email will be sent.

Default email:

```
Hello Ali Tanriverdi
You have missed the due date for assignment Test Module !! 
Due date 01/20/20 
Assignment Link: Test Module
```

The Following code can produce the email above:

```html
<div class='container'>
<h3> Hello {{user.first_name}} {{user.last_name}}<h3>
<br>
<p style='font-size:16px;'>Your assignment {{module.name}} :
<br>
Due date {{module.due_date}}
<br>
Assignment Link: 
<a href='{{link}}'>{{module.name}}</a>
</p>
</div>
```

Usage of Variables:

```
{{user.first_name}}-> First name of the user
{{user.last_name}} -> Last name of the user
{{module.name}} -> Name of the current module
{{module.due_date}} -> Due date selected for the assignment
{{link}}-> Link to the assignment
```

###### Assignment Completion Template

This section is used for the email templates sent when a user completes their assignments. The template you put in this section will be sent to the users to let them know that they have completed the assignment and can now have the certificate of completion. If this part is left blank, then the default email will be sent.

Default email:

```
Hello Ali Tanriverdi
You completed the Test Module course
Certificate Link: Certificate
```

The Following code can produce the email above:

```html
<h3> Hello {{user.first_name}} {{user.last_name}}</h3>
<br>
<p style='font-size:16px;'>You completed the {{module.name}} course</p>
<br>
<p style='font-size:16px;'>Certificate Link: 
<a href='{{link}}'>Certificate</a>
</p>
```

Usage of Variables:

```
{{user.first_name}}-> First name of the user
{{user.last_name}} -> Last name of the user
{{module.name}} -> Name of the current module
{{link}} -> Link to the certificate of completion
```
###### Completion Certificate

Default Completion Certificate:

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Default%20Completion%20Certificate.png">

The Following code can produce the certificate above:
```
<h3>{{user.first_name}} {{user.last_name}}</h3> has completed<br>
<b>{{module.name}}</b> module <b>{{module.version_name}}</b><br>
at<br>
<b>{{assignment.date_completed}}</b><br>
```
Usage of Variables for Certificate:

```
{{user.first_name}}-> First name of the user
{{user.last_name}} -> Last name of the user
{{module.name}} -> Name of the current module
{{module.version_name}} -> Name of version of the current module
{{assignment.date_completed}} -> Completion date of the assignment
```



### Update Module

Please use this section to update the capabilities of your module. It includes the same fields as Create New Module. Please See Create Module for reference. Only users with required permissions can edit/ update modules. This section requires Manage Modules Priviledge or requires the ownership to the module.

### Manage Versions 

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Modules/Module%20Versions.png">

Versioning enables users to use the same module name by letting them uploading a different training materials, which is intended to be an improved version of the previous training material, such as Compliance Training 2018,2019, etc. without affecting the archived data or the future materials. A module can only be  assigned to a user if it has a set current version, and only the current version can be assigned to a user, users or a group of people.

#### Creating New Version

This button is used to create a new version for the module. By creating a new version, you are creating yourself an area to upload your training material and also a possible material that you can use to assign to a user, users or a group of people, if and only if select the version you create as Current Version. Upload material can be a youtube type, Articulate-Tincan Type which are current supported by the systems. Other training type will be supported in the future

#### Modify Module Version

This button lets you to modify the version of that module that you used to reach the current page. By this button, you can manage your module version name or the type of the version which you can choose in the pre-populated list from the currently supported training material types. By selecting a proper type for your module version, you are letting our system to know how to process the material when you upload them.

#### Upload Module

Use this button to open a pop-up window in order to upload a supported training module for the selected module version. Please make sure that you are uploading the same/ correct type of training material that you specified either during the creating a new version or modifying the module version so that our engine can give you the best experience as you expect.

#### Make Current

In order to make the selected module version the current version you can use this button. Unless you make a version current version, you won't be to assign the module to any user, users, or to a group of people

### Manage Assignments

You can use the users' module assignments in this section. You can either see the people assigned to module or modify their assignments such as marking their assignments as attended, completed, passed, or deleting assignment from the user(s). You can also grade their work during marking their assignment as attended, completed, passed  if you'd like to manually edit a user's assignment. 

Marking a user's assignment as attended, you simply saying that the user just attended a non-gradable course which was your requirement. Once you mark a user assignment as attended, user  won't be able to access to that assignment anymore in their 'My Assignment' page. Furthermore, they will be able to that assignment in their history without having a certificate of completion.

Moreover, you can also mark user's assignment as Completed or Passed which will create a certificate of completion. If you'd like user to have a certificate, please mark their assignment as completed or passed. User can earn a certificate of completion by taking the course and acquire a valid score.

### Delete Modules

If you'd like to delete a module, you can use this button. This action is not advised in any situation, thus only users with certain privileges can delete a module. Deleting a module will not affect the archive records since the action of deleting is logged by the system.