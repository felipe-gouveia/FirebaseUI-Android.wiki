
# Documentation

| Evaluation Criteria | Description  | Grade  |  Commentary |
|---|---|---|---|
|  Documented Releases  | Are all releases documented with their corresponding changes? | 5 | All documentation of the project outside of github is found at https://firebaseopensource.com/projects/firebase/firebaseui-android/ |
|  Traceability of Changes  | Are all changes of features/bugs traceable to their corresponding code changes? | 3 |  Not found on the documentation outside of Github, but traceable inside of issues in Github. Traceability of changes should be kept from version to version also in the documentation with links to commits/issues on github |
|  Software Metadata  | Are all changes traceable to who/when/why? | 4 | Documentation outside of github does not provide this. But GitHub issues content provides all info. |
| Installation Instructions | Does the project provide any installation instructions to users?  | 5 | Yes. The project provides detailed information about how to add the library to your mobile application. https://github.com/felipe-gouveia/FirebaseUI-Android/#installation |
| Contributing Process Instructions  | Does the project provide any instructions on how to contribute? | 4 | Although present and really well explained about the licenses and requirements to contribute, the sample app is not cleared defined as a way to test for new contributors and that caused a bit of confusion |

# Source-code

| Evaluation Criteria | Description  | Grade  |  Commentary |
|---|---|---|---|
|  Follows strict code guidelines  | Does the development follows any code standards?  | 5 | Pushing to the repository is not possible unless a standard is followed |
|  CI Implementation | Is there any implemented environment for continuous integration?  | 5 | Yes. The project uses Travis CI to run automated tests for every push to the repository, this includes pull requests. https://travis-ci.org/firebase/FirebaseUI-Android |
|  Testing and Coverage |  Has unit tests implemented and provides code coverage analysis?  | 2 | We can see that unit tests have been implemented, but there is no code coverage analysis on the project, as far as we could tell |
|  Absence of duplicated code | Does the project provide a clean code without duplication of units? | 2 | Maybe this is an issue on reviewing the commits done to the repository where reviewers might not be taking this into account |
|  Easiness to Apply Corrective Maintenance  | Are new bugs discovered easy to be fixed?  | 4  | Based on issues 1572 and 1611 |
|  Simple Code Units  | Does the project comply with the "Write short units of code?"  | 1 | From our perspective as contributors, the files we dealt were usually way bigger than 15 lines of code. We recommend analyzing what classes could be split into smaller units |

# Community Support

| Evaluation Criteria | Description  | Grade  | Commentary |
|---|---|---|---|
|  Maintainers TTR  | How long do maintainers take to respond to opened issues?  | 4 | When Pull Requests were opened, maintainers took 1 day to a week to respond about approval or provide commentary |
| Community Profile  | Provides README, Code of conduct, Contributing, License, Issue templates and Pull requests template  | 4 | Provides a partial issue template that guides, but don't establish a standard? |


# How to calculate

The score is based on the linear sum of the grades divided by the number of graded items in the category:

* 4,1 a 5: Exceptional 
* 3,1 a 4,0: Very good
* 2,1 to 3,0: Good
* 0 to 2,0: Needs improvements

# Final Score by category:

1. Documentation: 4,2 (Exceptional)
2. Source-code: 3,16 (Very Good)
3. Community Support: 4 (Very Good)
