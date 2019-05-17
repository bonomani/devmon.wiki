Welcome to the devmon wiki!


VERSION 0.3.1b1.256.1

This is a work in progress, changes can occur without notice
but is should be the most stable release....

Thanks for all the work done and also all patch/ideas submitted !
Special thanks to W. Nelis and the devmon admins and devs !
Please feel free to fork again and ask for support !

ALL PATCH FROM SOURCEFORGE ARE NOW INTERGRATED IN THIS RELEASE
This fork is an amical one, mainly make devmon move again
A cooperation with original devs is desired and asked
To help the reinjection of this code to the original one, no major
code restructuration was done: you can still easely compare both code,
but this will limit the possible improvements. I waiting for your feedback
on how to continue.

FEEDBACK ALWAYS APPRECIATED
- I know we are in a stressed world and sometime when we expressed ourself to
  improve things, the message is not undestand: This is not my case: I will
  always thanks you for your remarks even the message is not cleari !

Major improvement
- Improved User-Friendliness
  - The 'Blue' color for test that are 'Disabled' and for fun !
  - Error reporting
    - Improved syntax of template error detection
    - Error propagation (see below)
  - Allow white space at the end of a line, but warn
  - Template creation
  - and soome bugs that affect freindliness
    - Continuation char on multiline (a feature of 'transform only)
    - Wrong error line number reported
    - AUTOMATCH parsing (empty threshold that match any value like
      catching error message)
  - Multiple tables support in a test with 1 table (anyone) graphed
    (not only the last one as before)
    - Table sort option:  "TABLE: SORTDisplay a table based on num value

  - Runtime graph for devmon Xymon test 'dm' (thanks to W. Nelis)
    to check the performance through the time