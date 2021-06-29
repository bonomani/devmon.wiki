This Devmon version is not the Devmon version linked by Xymon, nor approved by anyone involved in previous developpement of Devmon. But I like Devmon and Xymon so much that I decided to improve it, but be warned:
- I am not a developper...and english is not my natural language...
- I develop mainly things I can use and only if I can test them
- I can introduce breaking changes without notice (mainly because I am a poor developper that can introduce bugs), but I do my best to avoid them!
- Use it at your own risks !

Now, that you have been warned: it is a pleasure to share it with you !
- Do not hesitate to contact me through github issues
- I will do my best to help you if you needed it
- If you have an idea or if you want to developp something, please do it and/or post it on github issue (no restriction, you can also improve this wiki)
- I will try to integrate your work as much a possible.

Code of conduct: 
- Kindness : I try to be kind, please do the same! Be constructive and give facts. Forgive a lot, as this is difficult to have the Big Picture and to explain every choice, but dont be afraid to tell me what you think, I will do the same and then it is done: I know what you think, you know what I think,  I am not resentful and I prefer animated discussion than other....so do not hesitate to tell me your mind

Guide lines: 
- Openness: Developpement should not reduce features and try to enlarge possibilities...(easier to say that to do!)


Roadmap: 
- The issues label as "enhancement" have chance to be developped
- If you would like a feature to be developped, create an issue or simply add a comment in an existing one (Like "I would like this feature too!") 

Best practice:

1. Use modern default:
   - use strict;
   - use warning;
   - use utf8; 
   - [Tutorial Perl Short Tutoral]
     - [Perl References](https://wiki.ubiqui2s.com/doku.php?id=fr:tricks:perlre)
     - [Perl Arrow Notation](https://wiki.ubiqui2s.com/doku.php?id=fr:tricks:perlarrow)
     - [Perl Context](https://wiki.ubiqui2s.com/doku.php?id=fr:tricks:perlcontext)
     - [Perl Other](https://wiki.ubiqui2s.com/doku.php?id=fr:tricks:perlother)
2.  Indentation: 
    - 3 chars
    - no tabs

3.  Variable name: Best practice
    - Avoid CamelCase and variation: use underscore
    - As short as possible to describe the "function" of the var: sample my $desc = "devmon is cool"
    - but 
    - with or without "s" at the end: 
      - scalar($) and hash(%) without "s"
      - array(@) with an "s"
    - Avoid ambiguous names
      - last (final or previous)
      - set (adjust or collection)
      - left (direction or what remains)
      - right (direction, correct or entitlement)
      - no (negative:non or number)
      - record (verb or noun)
      - second (time or position)
      - close (nearby or shut)
      - use (active_usage or category of function)
      - term (terminal or termination)
      - temp (temperature or temporary)
      - val (value or valid)
    - Avoid too short name that that dont give a real benefit: prefer good readability
       - prop(erty), val(ue), str(ing), num(ber), idx(index), but use it as postfix {variable}_XXX
       - i, j, k, x, y, z
     - Do not use
       - list, set, value, equals, data, var, 
              
     - Quantity:
       - {variable}_count
         - Array: {variable}s_count
         - Hash:  {variable}_count
       - Linear Structure: Array, hash, list ->{variable}_count
       - Non-Linear Structure: Tree set: -> {variable}_count, ?
     - Prefix
       - format: as_number, as_string, 
       - bollean: is_number
