### No '_' prefixes for fields
If ambiguous, use 'this.' prefix.
Source: https://stackoverflow.com/a/9782851 

### { is preceeded by a newline
Reason: Apparently this is a C# [convention](https://softwareengineering.stackexchange.com/questions/236995/why-do-c-developers-newline-opening-brackets). Examples of Microsoft's C# [coding convention page](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions#layout-conventions) are also like this. 

### PascalCase, camelCase, ALL_CAPS
- PascalCase: method names, properties ([what are properties?](https://www.w3schools.com/cs/cs_properties.asp))
- camelCase: local and field variable names
- ALL_CAPS: constants

### No omitting {} surrounding one-line if bodies
Reason: Invites future errors.

### No abbreviations
Reason: What is "obvious" is subjective. No forcing the reader to investigate what the name means.

Exception: Short and quickly recognizable lambda expressions.

### Misc
- use auto formatting
- no premature generalization / optimization
- general [clean code rules](https://clean-code-developer.de/die-grade/)
- don't forget these:
  * [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
  * [KISS](https://en.wikipedia.org/wiki/KISS_principle)
  * [SOLID](https://en.wikipedia.org/wiki/SOLID)
  * [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)

# Collaboration Guidelines
- small commits, explanatory commit message
- small PRs