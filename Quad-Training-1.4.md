## Table of Contents:
1. Git commit message  
1.1. [Components](https://github.com/kimchhunnn/quad-kt-training/wiki/Quad-Training-1.4--1/_edit#3-components-of-git-commit-message)  
1.2. [Template](https://github.com/kimchhunnn/quad-kt-training/wiki/Quad-Training-1.4/_edit#full-commit-message-template)  
1.3. [Single-line](https://github.com/kimchhunnn/quad-kt-training/wiki/Quad-Training-1.4/_edit#single-line)  
1.4. [Seven rules](https://github.com/kimchhunnn/quad-kt-training/wiki/Quad-Training-1.4/_edit#the-seven-rules-of-a-great-git-commit-message)

***

### 1. Git commit message
#### Components of git commit message:
There are 3 components in git message:
1. **Style:**  
Markup syntax, wrap margins, grammar, capitalization, punctuation. Spell these things out, remove the guesswork, and make it all as simple as possible. The result will be a remarkably consistent log that's not only a pleasure to read but that actually does get read regularly.
2. **Content:**  
Information of the commit message (if any), including Summary/Subject, Explanation, Problem and any other necessary information.
3. **Metadata:**  
Side information such as Issue tracking IDs, pull request numbers, etc. which need to referenced.


#### Full commit message template
```
[Subject]:
Summarize changes in around 50 characters or less

[Body]:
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
#### Single-line

Firstly, not every commit requires both a subject and a body. Sometimes a single line is fine, especially when the change is so simple that no further context is necessary. Example:
```
Fix typo in introduction to user guide
```
#### The seven rules of a great Git commit message
1. **Separate subject from a body with a blank line**   
When a commit message requires more explanation and context, meaning, the message body is required, a body must be separated by a blank line from the subject. 
2. **Limit the subject line to 50 characters**  
Try to keep the subject line at 50 characters, but if you cannot consider 72 is the hard limit.

> Tip: If you’re having a hard time summarizing, you might be committing too many changes at once.

3. **Capitalize on the subject line**  
Begin all subject lines with a capital letter. i.e. `Fix typo in introduction to user guide` instead of `fix typo in introduction to user guide`

4. **Do not end the subject line with a period** 
Trailing punctuation is unnecessary in subject lines. Besides, space is precious when you’re trying to keep them to 50 chars or less.

5. **Use the imperative mood in the subject line**  
The best way to write a short, effective and hit-the-point subject line is to use imperative mood instead of the indicative mood. Example:  
`Fix Sign-in button` instead of `The Sign-in button is fixed`  
A Rule of thumb:  
Your subject line is imperative enough if it makes sense when complete the following sentence:  
* If applied, this commit will **_your subject line here_**

Example:  
* If applied, this commit will fix sign-in button
* If applied, this commit will update loading icon.  

Notice how this doesn’t work for the other non-imperative forms:  
* If applied, this commit will changing behavior of X
* If applied, this commit will more fixes for broken stuff

> Info: The imperative mood is a grammatical mood that forms a command or request.

6. **Wrap the body at 72 characters**  
Git never wraps text automatically. When you write the body of a commit message, you must mind its right margin, and wrap text manually.
The recommendation is to do this at 72 characters so that Git has plenty of room to indent text while still keeping everything under 80 characters overall.

7. **Use the body to explain what and why vs. how**  
The information in the body of the message should explain what and why of the commit only. Thus, a future committer will have a better understanding of what and why did you do as such. Regarding how, he/she can see the diffs.

***
Ref:
* Commit message by **Chris Beams**; https://chris.beams.io/posts/git-commit/