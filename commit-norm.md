## commit message format
* Each commit message contains "header，body and footer"
* where header has "type，scope and subject", as below:

### /< header /> ( /< type /> ( /< scope/> ): /< subject/> )
// blank line
### /< body/>
// blank line
### /< footer/> 
commit message norm
total norm
* 【demand】header；
* 【avoid】nonsense message such as: fix bug, no message et.

### Type：
【demand】lowercase；
【demand】one of list below:
* feat：new function
* fix：a bug has fixed
* docs：only documentation changes
* style：only code format
* refactor：not new function and no bug fixed
* perf：better performance
* test：add new test case or modify existed case
* build：for dependency, build or CI.
* revert：revert to version before.

### Scope：range to affect
【demand】lowercase only；
【demand】refer to functional module；
【demand】use '/' for multi layers