# perf wiki

This content from perf.wiki.kernel.org to markdown format.
- https://lore.kernel.org/linux-perf-users/7f2b1c74-4087-4da4-94eb-51d37f3d8fc2@gmail.com/T/#u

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