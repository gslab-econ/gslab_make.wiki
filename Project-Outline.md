## Workplan

| Task | Status | Issue Number | Lead | 
| :--- | -----: | -----------: | ---: | 
| <ul>Remove outdated features for `gslab_make`</ul> | | [5](https://github.com/gentzkow/gslab_make/issues/5) | | 
|   <ul><ul><li>Remove `get_externals` and `get_externals_github`</li></ul></ul>| <ul><li> [X] </li></ul> | | <ul>**@jcconway**</ul> | 
|   <ul><ul><li>Remove SVN-related features</li></ul></ul>| <ul><li> [X] </li></ul> | | <ul>**@z-y-huang**</ul> | 
|   <ul><ul><li>Flag other features for potential removal</li></ul></ul>| <ul><li> [X] </li></ul> | | <ul>**@jcconway @z-y-huang**</ul> | 
| &downarrow; | | | | 
| <ul>Debug code for `gslab_make` | <ul><li> [X] </li></ul> | [7](https://github.com/gentzkow/gslab_make/issues/7) | | 
| &downarrow; | | | | 
| <ul>Update unit tests for `gslab_make`</ul> | <ul><li> [X] </li></ul> | [9](https://github.com/gentzkow/gslab_make/issues/9) | <ul>**@jcconway**</ul> | 
| <ul>Refactor code for `gslab_make`</ul> | <ul><li> [X] </li></ul> | [8](https://github.com/gentzkow/gslab_make/issues/8)  | <ul>**@z-y-huang**</ul> | 
| &downarrow; | | | | 
| <ul>Implement new features for `gslab_make`</ul> | <ul><li> [ ] </li></ul> | [10](https://github.com/gentzkow/gslab_make/issues/10) | <ul>**@z-y-huang**</ul> | 
| <ul>Integrate `gslab_make` with simplified template</ul> | <ul><li> [ ] </li></ul> | | | 

## To dos

* Add error trapping for Stata (and possibly other software packages). In case of Stata should scan log file to identify r(###) error messages and print a warning to the user in the case that an error is detected (maybe giving the user a chance to either abort or continue).