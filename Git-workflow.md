## Git Workflow

We follow a strict [Git flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow/) process

Development Branch : **master**  
Production Branch : **production**

This is a rough outline of what a contributor's workflow looks like:

Create a feature branch from the development branch **master**.  
Make commits of logical units.  
Make sure your commit messages are in the proper format (see _Git Commit Log Format_).  
Make sure the tests pass, and add any new tests as appropriate.  
When tests pass, merge into development branch **master** by completing the feature.
You may push feature branches.  
Once a feature is completed (and merged into master), the feature branch will be removed, also remember to remove that feature branch from remotes.

## Git Commit Log Format

### Long Format

We follow a rough convention for commit messages that is designed to answer two questions: what changed and why.  
The subject line should feature the what and the body of the commit should describe the why, in present tense form.  
We use project specific tags in the header and reference issue numbers in the footer.  

example:
```
[DB] adds new AerostatTags schema

AerostatTags is a schema for
the join table "aerostat_tags"
so that Aerostat can have
a n-n relationship with Tag

Resolves AIR-138
```

The format can be described more formally as follows:
```
[<TAG>] <what changed>
<BLANK LINE>
<why this change was made>
<BLANK LINE>
<footer | reference issue #>
```
The first line is the subject and should be no longer than 70 characters.  
The second line is always blank.  
The other lines should be wrapped at 80 characters.  
This allows the message to be easier to read on GitHub as well as in various git tools.

### Short Format

Use the short format only if the entire log fits on one line (70 characters, without the why)

example:
```
[LAB] AIR-138 tests AerostatTag model
[LAB] tests AerostatTag model resolves AIR-138
```

The format can be described more formally as follows:
```
[<TAG>] <issue #> <what changed>
[<TAG>] <what changed> <changing issue # status>
```