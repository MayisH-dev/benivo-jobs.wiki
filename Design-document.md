# Design document for the assignment

## Proposed User Interface design

![ui](images/ui.png)

## Current requirements include:

- Ability to search by job category, location and title
- Ability to use advanced filters from left side
- Ability to bookmark any of posted jobs, when job is bookmarked change the state of the button, keep the state in database
- Review details of any job ( basic design for details page )

## Additional requirements based on my observations include:

- Full text search on keywords associated with the job openings (such as skills)
- Dynamically changing filter fields based on search results (e.g. if jobs in Software Engineer category with locations based in Yerevan are only full time, the UI should not display Part Time as a potential filter for the active result set)
- Consider supporting markdown as a simple display engine for the details page

