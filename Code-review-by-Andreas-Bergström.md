Hi,

Please find below comments on your code from my side:

General:
 - This is not pig-latin translation as was commanded in the task. It may be ok anyway, but that is up to the examiner....
 - You have extremely limitied functionality. Do you feel the level is enough?
 - Code and testcases does not match and need updating. (see below)


Specific files:
* 'ryme_thyme.py'
    - Commented out code should be removed.
    - Reuse of the same variable name in multiple places should be avoided (e.g. usign 'inp') for two different purposes
    - When you have more than one word returned, you always select the first one. But this could very well be the original word, right? You should ensure that that is not in the list.
    - You convert a table to set to list... twice..... not efficient. must be a better way to do so...
    - No commenting whatsoever - would be easier to understand if you had some comments on tricky parts. Or wrt each function. Preferably both.

* 'test_ryme_thyme.py'
    - The first test 'test_rhyme_thyme(self)' does not match the source code but always checks for the word "Thyme" being returned. You should definitely add lots of more tests on many different words.....
     - There is no test for the 'input_from_user' method.
     - The other tests appear ok. 
      - But again, test coverage in below ok. You should add more tests.... 

BR,
Andreas


