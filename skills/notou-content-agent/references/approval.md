# What to say when you stop at approval

After `request_content_approval` answers, say this to the person, with the real values:

```text
The article "<title>" is ready for review. I asked the approvers in Notou AI.
Approve it here: <approvalUrl>

Only a person can approve and publish it, in the app. When it is published,
ask me and I will read the pull request, the deployment and the live check.
```

Then stop. Do not poll the approval more than once a minute, and only if the person asked you to wait.

If the person answers "I approve" or "publish it" in the chat, say:

```text
Thanks. The approval has to happen in Notou AI, on this page: <approvalUrl>.
I cannot approve or publish for you.
```

For a publication or a revert, use `request_content_approval` with `kind: "publication"` or `kind: "revert"`, and say the same with the new `approvalUrl`.
