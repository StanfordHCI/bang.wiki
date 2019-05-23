`SSH` can be set up to make accessing it a bit more streamlined allowing you to log in with just `ssh bang` or similar.

1. Use `ssh-add` followed by your key location to add the key to the SSH agent. This avoids the need to do `-i ~/.ssh/key.pem` at every login.
2. Create a file in `~/.ssh` called `config` and put the following text in it. (this example will set up the bang server)
```powershell
Host bang
    HostName c01.dmorina.com
    User ubuntu
```

Now you can log in with `ssh bang` or `mosh bang` and you can move files with `scp bang:file destination`