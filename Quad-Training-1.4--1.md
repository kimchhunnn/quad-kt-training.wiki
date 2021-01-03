### Table of Contents:
1. Git commit message  
1.1. Components  
1.2. Template

3 components of git commit message:
1. Style.
Markup syntax, wrap margins, grammar, capitalization, punctuation. Spell these things out, remove the guesswork, and make it all as simple as possible. The end result will be a remarkably consistent log that's not only a pleasure to read but that actually does get read on a regular basis.
2. Content.
What kind of information should the body of the commit message (if any) contain? What should it not contain?
4. Metadata.
How should issue tracking IDs, pull request numbers, etc. be referenced?

##### Full commit message template
```
[Subject]:
Summarize changes in around 50 characters or less

[Body]
Explanatory:
- Explanatory text should be included only when necessary
- Wrap it to 72 characters per line, manually
- Body has to be separated from the subject by a blank line

Problem solved by this commit:
- Explain the problem that this commit is solving
- Focus on why you are making this change
- Side effects or other unintuitive consequences of this change

Further paragraphs, if needed:
 - Bullet points are okay, too
 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

[Footer, if any]:
If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```





***
Ref:
* Commit message by **Chris Beams**; https://chris.beams.io/posts/git-commit/