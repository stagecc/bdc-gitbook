# Keeping Your Credentials Secure

Treat both your personal access token and your public access key like a password.

{% hint style="danger" %}
Your personal access token grants access to participant-level data you are authorized to access. It is strictly personal. Do not share it with anyone, including collaborators on the same project.&#x20;
{% endhint %}

Recommended practices:

* **Store your credential in a separate file**, such as `token.txt`, and read it into your code. All the example code on the API page and in this guide follows this pattern.
* **Never paste your credential directly into a notebook or script.** Notebooks are often shared, exported, or saved with their output, which can expose the credential.
* **Keep credential files out of version control.** If you use Git, add your token file to `.gitignore` so it is never pushed to GitHub or another repository.
* **Be careful with shared workspaces.** If you clone a _BDC-Terra_ workspace or _BDC-Seven Bridges_ project that others can access, make sure your token file is not visible to them.
* **Refresh your token if you think it was exposed.** Select **Refresh** on the **API** page to get a new personal access token. This deactivates your old token immediately, so update your token file in every place you use it, including notebooks on cloud platforms.
