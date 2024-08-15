# perf wiki

This content from perf.wiki.kernel.org to markdown format.
- https://lore.kernel.org/linux-perf-users/7f2b1c74-4087-4da4-94eb-51d37f3d8fc2@gmail.com/T/#u

How to mirror Github → Gitlab
- https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository#mirroring-a-repository

# Easy Linux Kernel contribution guide

## Using Gmail

1. Go to gmail and enable the IMAP.
- https://mail.google.com/mail/u/0/?ogbl#settings/fwdandpop

![image](https://github.com/user-attachments/assets/fef7f46a-6fb0-45c2-8070-2e406ac9e795)

2. Go to [2-step verification](https://support.google.com/accounts/answer/185839) and [App Passwords Page](https://myaccount.google.com/apppasswords) and Setup App Passwords.

![image](https://github.com/user-attachments/assets/627e2cf9-c06a-4ab7-b112-529380390a02)

3. You can add your Google 2-step verification APP password directly into the `smtpPass` field in your `~/.gitconfig` file to use it.

```
[user]
        email = This-is-my-gmail@gmail.com
        name = This is my Name

[sendemail]
        confirm = always
        smtpServer = smtp.gmail.com
        smtpServerPort = 587
        smtpEncryption = tls
        smtpUser = This-is-my-gmail@gmail.com
        smtpPass = CAUTION-THIS-IS-APP-PASSWORD-FILED-DO-NOT-DISCLOSE-ANYONE
```

4. You can try sending an email to yourself to make sure everything is working correctly.

```
 $ git send-email --to='This-is-my-gmail@gmail.com'
```

## Make some patch file

Staging your updated code.

```
 $ git status
 $ git add <modified or added file path>
```

Create a commit message using an existing commit as a reference and customizing the content, formatting, etc.

Add summary commit message
```
 $ git commit
```

If you need some update your commit, then do `--amend`.

If you need to updating previous commit, update your commit.
```
 $ git commit --amend
```

Check up your commit.
```
 $ git log -p
```

Make a patch file.
```
$ git format-patch -1
$ ls
0000-MY-PATCH.patch
```

Check my patch file. And update if there are messages.
```
$ scripts/checkpatch.pl 0000-MY-PATCH.patch
```

## git send-email patch

We can use smtp-pass parameters.
```
$ scripts/get_maintainer.pl $MY_PATCH_APPLIED_FILE
```

```
$ git send-email --smtp-pass=$APP_PASSWORD  --confirm=always  --to='I am Maintainer <maintainer@mail.com>; I am Reviewer <reviewer@kernel.org>' --cc="this-is-mailing-lists@vger.kernel.org" -M -1
```

You can check the 2xx message when mail sent from your terminal and go to search the corresponding part on `this-is-mailing vger` in the google search bar.

