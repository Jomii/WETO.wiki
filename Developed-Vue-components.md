During the project three new components were created: login, submission, and grading component. New JSON APIs were also added to provide JSON data needed by the components. The APIs were added by adding new JSON endpoints to the back end struts configuration files.

The components were created with the idea of them being used together in the Task-page, where all the functionality related to a task would be combined. By having the components available on the Task-page the user could create submissions and view the task's grade from one page, instead of switching between different tabs. 

## Login component
The developed login component serves as a simple back up to the single sign-on service used by the production version. Additionally it serves to provide developers a way to log in to the system without using the old front end just for logging in.

## Submission component
The submission component is used to create submissions and upload submission files for tasks. Creating submissions was combined with the file upload to reduce the steps users need to make when creating submissions. Submitted files can be viewed from a table containing the files uploaded to a submission. The files can also be downloaded or deleted from the submission table.

## Grading component
The TaskGrading component created provides a way to view grades given to a task. The component also shows the user the score range and the overall score for the task.

