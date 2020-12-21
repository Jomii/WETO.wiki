The ideas for further development listed below consist of features or qualities of the system that were identified during the project but did not fit into the scope of the project. The ideas are ordered from the most important to the least important and it could be used to serve as a basis for a future project continuing development on the new front end.  

1. Add encryption for the user’s password when logging in to WETO, change likely needed in the single sign-on service in addition to the front end. 
2. Verify required code changes needed for accessibility support and implement them (what changes are required beside proper html tags and alt descriptions). 
3. Fix file submission back end API to update file instead of adding a duplicate. 
4. Further improve the website’s overall structure by removing tabs or adding a better way of handling them via the API, as they were evaluated to cause usability issues in the usability tests. 
5. Update front-end npm (Node Package Manager) dependencies. 
6. Develop component for editing documents in the browser. 
7. Further improve the usability of the website on all screen resolutions and platforms (such as mobile, tablet, laptop, ultrawide and 4K monitors). Inspired by: https://css-tricks.com/optimizing-large-scale-displays/ 
8. Implement peer-review texts to show in the grading component instead of the placeholder texts. 
9. Potential implementation of breadcrumb navigation. 
10. Add a way to identify anonymous reviewers for example with a number id. 
11. Change the submission component so that it will not allow editing an existing submission if the submission period has passed (this only happens for teacher accounts). 
12. Improve JSON APIs by reducing their size. Go through the APIs and remove unnecessary fields from the responses as some contain “longestString” field with ~2 billion characters. See https://struts.apache.org/plugins/json/#excluding-properties 
13. Implementation of dark mode. 

In addition to this list, the expert review summary contains a prioritized list of found usability problems that can be used as a basis for focusing development effort on the teacher views. The results of the expert review and usability evaluation of the old student front end should also be referred to with future development as they highlight some of the issues that were found and point to where attention should be paid when implementing the remaining features of the system. 