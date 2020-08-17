# Subjects / Assignments / Statements
 Caution : Data will be kept for 5 years to contribute in research. "Deletion" considers user point of view, but doesn't mean data is deleted from database.

## Subjects
### Management
 - Allows you to create statements and assignments
 - Upon deletion, all related statements and assignments will be deleted too
 - Version of a subject is updated when a the next assignment created would be different than one of the current version subject : 
     - When a statement is updated, while it has results on an assignment
     - When a statement is deleted from the subject, while it has results on an assignment 

### Sharing
 - You can share a subject with other teachers
 - You can not edit a subject shared with you
 - If you delete a subject, it will disappear from shared subject list of other teachers

### Import
 - You can import a subject shared with you to have your own version of it, that you will be able to edit
 - Imported subject will have the shared subject they came from marked as their parent
 - You can import a statement from a shared subject into one of your subjects without importing the whole subject

## Statements
### Creation
 - A statement is created from a subject
 - A new statement is also added to all assignments of the subject

### Edition
 - When editing a statement which is used by a sequence with results, a duplicate of the statement is created in database. All existing results using the statement will refer to the old one, and the duplicated one will be modified then linked to all sequences as an update.
 That new statement will also have its version value increased by one
 - When editing a statement not linked to results yet, the statement is updated, and all sequences will use the updated version.

### Deletion
 - When a statement is deleted from a subject it will not appear in new assignments.
 - The sequences without results will be deleted from an assignment upon deletion of the linked statement.
 - The sequences with results will not be deleted from an assignment upon deletion of the linked statement.
 - If a statement is linked to the last sequence in an assignment, opened newly empty assignments will redirect to the subject management page upon refresh

### Copy
 - A statement cannot be copied into a subject shared with the user
 - A statement can be copied to any of the user existing subject. It can be copied to the same subject(duplicate the statement) or another one

## Assignments
### Creation
 - An assignment is created from a subject
 - A new assignment is filled with the statements of the subject from where he's created
 - If an assignment has no sequences you cannot open the player associated

### Deletion
 - Deleting an assignment also deletes the linked sequences
 - Deleting an assignment only deletes linked statements that are deleted from the subject, and not linked to any other assignment