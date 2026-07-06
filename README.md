# demo-tf

Demo terraform repo for use with devcontainers.

Upon starting the opentofu devcontainer, I wanted to write some dummy tf code, commit it and push it to a (new) GitHub repo (this one).

Here's what I did:

1. run the opentofu devcontainer from github.com/pfarikrispy/devcontainers and open vscodium
2. in vscodium, make sample tf content:
3. ```bash
   mkdir -p modules/eks
   touch main.tf vars.tf locals.tf providers.tf versions.tf
   git init -b main
   git add modules/*
   git commit -m "sample content"
   git remote add origin <this repo>
   git push
   ```

> One caveat:
>
> Since the devcontainer is completely new/fresh, there was no `git` user and email. Git warned me and once I defined `user.email` and `user.name`, git worked as expected.
