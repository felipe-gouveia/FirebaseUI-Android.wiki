
# Documentation

| Avaliation Criteria | Description  | Grade  |  Commentary |
|---|---|---|---|
|  Documented Releases  | Are all releases documented with their corresponding changes? | A| All documentation of the project outside of github is found at https://firebaseopensource.com/projects/firebase/firebaseui-android/ |
|  Traceability of Changes  | Are all changes of features/bugs traceable to their corresponding code changes? | C |  Not found on the documentation outside of Github, but traceable inside of issues in Github. Traceability of changes should be kept from version to version also in the documentation with links to commits/issues on github |
|  Software Metada  | Are all changes traceable to who/when/why? | B | Documentation outside of github does not provide this. But GitHub issues content provides all info. |
| Installation Instructions | Does the project provide any installation instructions to users?  | A | Yes. The project provides detailed information about how to add the library to your mobile application. https://github.com/felipe-gouveia/FirebaseUI-Android/#installation |
| Contributing Process Instructions  | Does the project provide any instructions on how to contribute? | B | Although present and really well explained about the licenses and requirements to contribute, the sample app is not cleared defined as a way to test for new contributors and that caused a bit of confusion |

# Source-code

| Avaliation Criteria | Description  | Grade  |  Commentary |
|---|---|---|---|
|  Follows strict code guidelines  | Does the development follows any code standards?  | A | Pushing to repository is not possible unless if standard are followed |
|  CI Implementation | Is there any implemented environment for continuous integration?  | A | Yes. The project uses Travis CI to run automated tests for every push to the repository, this includes pull requests. https://travis-ci.org/firebase/FirebaseUI-Android |
|  Testing and Coverage |  Has unit tests implemented and provides code coverage analysis?  | D | We can see that unit tests have been implemented, but there is no code coverage analysis on the project, as far as we could tell |
|  Absence of duplicated code | Does the project provide a clean code without duplication of units? | D | Maybe this is an issue on reviewing the commits done to the repository where reviewers might not be taking this into account |
|  Easiness to Apply Corrective Maintenance  | Are new bugs discovered easy to be fixed?  | B  | Based on issues 1572 and 1611 |
|  Simple Code Units  | Does the project comply with the "Write short units of code?"  | E | From our perspective as contributors, the files we dealt were usually way bigger than 15 lines of code. We recommend analyzing what classes could be split into smaller units |

# Community Support

| Avaliation Criteria | Description  | Grade  | Commentary |
|---|---|---|---|
|  Maintainers TTR  | How long do maintainers take to respond to opened issues?  |B| When Pull Requests were opened, maintainers took 1 day to a week to respond about approval or provide commentary |
| Community Profile  | Provides README, Code of conduct, Contributing, License, Issue templates and Pull requests template  | B  | Provides a partial issue template that guides, but doesn't establish a standard? |


# Calculation
The score is based on the linear sum of the grades weighted by their individual scores divided by the number of graded items in each group as follows:
* A - Weight 0.3 (Final score: Range 18 to 20)
* B - Weight 0.2 (Final score: Range 16 to 17.9)
* C - Weight 0.2 (Final score: Range 14 to 15.9)
* D - Weight 0.3 (Final score: Range 10 to 13.9)
* E - Weight 0.4 (Final score: Range 0 to 10)

1. Documentation


