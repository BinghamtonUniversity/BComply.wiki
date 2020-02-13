### Create New Report

This section is used for reporting purposes. You can build or manage various reports in this section. Having a little SQL knowledge will be helpful for the usage of this section. Such as, by creating a report that has all the users who completed a specific module will help you to see all of completed users or groups for that specific assignment. You can also make create more filters to help you categorize users or group in more specific ways depending on your needs, such as you list all of the users who has 'doe' in their last name and also whose job title is 'Supervisor' and etc. Only users with 'report' privilege or owner privilege can run or see reports

### Edit Description

Editing description of a report will help the user of that report to understand the role/ job or capabilities of that report. Adding more details in the description of the report will help the user this report. You can also update the name or the owner of this report if you have required administrator privileges.

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Reports/Reports%20Edit.png">

### Configure Query

By configuring the query for your reports, you are making your SQL Query to run in a way you want to list the users or groups. You can add more filtering as you need by simply selecting a column name with a proper 'and'/'or' statement.

The list in this query builder is used as selecting the columns/ fields you would like to include to your report.For example, if you choose to use user_id,date_due, you will have user_id and date_due fields as your report columns.

You can think of this whole section as your pre populated SQL Query builder.

Detailed Explanation with Field Names

Additional Columns : The columns those will be included to your report

Global AND/ OR: Basically used for FROM statement for you to choose your 

Columns: A column you are selecting from. If the list element is users.first_name, then it means that you are selecting first_name column in users table and etc.

Conditional: Enables you to apply your conditional value you entered in Value field that is next to it.

For example: If you select '=' in the list and enter 'John' the value field, your filter set to if the name is 'John' then find it. Please note that the search is case sensitive.

To sum up, using all of the information we mentioned above, the query result will provide you 

User_id of all records from users table that is 'John' in first name column

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Reports/Reports%20Configure.png">

Report Run Result Example:

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Reports/Report%20Results.png">

Bulk Assignments
----------------

Bulk assignment is an assignment that is used for mass assignments. For example, you can create a bulk assignment rule to assign a training to all of the members of a group. By doing this, you won't have to assign those users one by one but instead it lets you to make mass assignment. In order to make a bulk assignment, firstly, you need to have sufficient administrator privilege for assignment and create rules for your assignments. For example, you can assign a training module to a group and you can also set a rule if a new member is added to a group they will also be assigned to that assignment or you either choose to assign later to users at a certain time that you specified.

In order to activate the auto assign a newly added member to a group assignment you need to check 'Auto Assign' in your bulk assignment 'Configure' section. By clicking Test Run you can see the result of your job without actually running it, so when you set an auto assignment rule you'll be able to see the result of it before it runs. 

Your job will only run if either you choose auto assign which is going to be run every time a group member is added unless you checked for later assignment date or press 'run' for your selected bulk assignment rule.

### Create New Bulk Assignment

Creating a new bulk assignment by simply naming and giving a description. The clearer description you provide, the better the user of this rule will understand the role, capability and other jobs of this rule.

### Edit Description

Editing a new bulk assignment by simply naming and giving a description. The clearer description you provide, the better the user of this rule will understand the role, capability and other jobs of this rule.

### Configure

You can set your rules for your bulk assignment in this section. You can use the information provided below as a reference point for your usage.

Module To Assign: Select a module version

Due Date Date Format

Fixed  Date: User sets a fixed due date

Days From Today(or Assignment Date if assignment is set for a later date)

Auto Assign:  Use this option if you want auto-run this rule whenever group memberships or user attributes change

Assign Later: Use this option if you want assign later with this bulk assignment rule

GLOBAL AND/ OR: To set a global query condition

AND / OR: To set conditions for bulk assignment

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Bulk%20Assignments/Bulk%20Assignment%20Query%20Builder.png">

Bulk Assignment Test Run Example:

<img src="https://github.com/BinghamtonUniversity/BComply/blob/aliTest/docs/Bulk%20Assignments/Bulk%20Assignment%20Test%20Run.png">