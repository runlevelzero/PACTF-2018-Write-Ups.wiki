# The Problem
The code samurai (also known by his pseudonym Nicholas) was making some final optimizations on his program when… he accidentally decapitated it.

Download the samurai’s repository: [go git it.tar.bz2](https://2018.pactf.com/static/ctfproblems/1c4e67a4-9fd7-4d11-b8e1-5f528344c01b/go_git_it.tar.427f1b62f4aa.bz2)

## Hint
Perhaps ‘chopping a branch off a tree’ would be the more precise analogy.

***

# The Solution
The answer to this problem teaches you some basic git recovery skills, and some Google-fu.
The answer can be had from looking up a [github tutorial](https://gist.github.com/jbgo/1944238) on how to recover branches.
Here are the commands you run
> $ git reflog
then you get this 

after that then you run this command to checkout that branch
> $ git checkout -b branch-name 01ab394

then the answer is in the readme
> $ cat README.md

and it is at the bottom:
3x3rc1z3_caut10n_wh3n_d3tach1ng_ur_h3ad