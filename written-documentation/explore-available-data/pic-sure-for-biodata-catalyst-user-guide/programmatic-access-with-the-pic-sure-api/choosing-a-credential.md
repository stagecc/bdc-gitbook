# Choosing a Credential

## About Credentials

Every request to the PIC-SURE API must include a credential. There are two types, and the one you need depends on what stage of your research you are in.

|                                                        | Public Access Key | Personal Access Token |
| ------------------------------------------------------ | ----------------- | --------------------- |
| Account or login required                              | No                | Yes                   |
| Search publicly available data dictionary information  | ✓                 | ✓                     |
| Filter on phenotypic variables                         | ✓                 | ✓                     |
| Retrieve obfuscated counts for feasibility assessments | ✓                 | ✓                     |
| Filter on genomic variants                             | –                 | ✓                     |
| Retrieve authorized, participant-level data            | –                 | ✓                     |

#### Use a public access key if you are…

* Exploring what data is available before applying for access.
* Assessing whether a study has enough participants who meet your criteria (feasibility).
* Pulling the data dictionary into your own tools.
* Not yet registered or approved for data access.

You can request a public access key from the **API** page without logging in. A short verification check is required.

#### Use a personal access token if you are…

* Retrieving participant-level data for analysis.
* Filtering on genomic variants.
* Running notebooks on _BDC-Seven Bridges_ or _BDC-Terra_ against data you are authorized to access.

Your personal access token is shown on the **API** page after you log in. It only grants access to studies you have been authorized to access (for example, through dbGaP approval). If you expect to see a study and do not, check that your data access request has been approved.

### Keeping Your Credentials Secure

Treat both your personal access token and your public access key like a password.

\{% hint style="danger" %\} Your personal access token grants access to participant-level data you are authorized to access. It is strictly personal. Do not share it with anyone, including collaborators on the same project. \{% endhint %\}

Recommended practices:

* **Store your credential in a separate file**, such as `token.txt`, and read it into your code. All the example code on the API page and in this guide follows this pattern.
* **Never paste your credential directly into a notebook or script.** Notebooks are often shared, exported, or saved with their output, which can expose the credential.
* **Keep credential files out of version control.** If you use Git, add your token file to `.gitignore` so it is never pushed to GitHub or another repository.
* **Be careful with shared workspaces.** If you clone a _BDC-Terra_ workspace or _BDC-Seven Bridges_ project that others can access, make sure your token file is not visible to them.
* **Refresh your token if you think it was exposed.** Select **Refresh** on the **API** page to get a new personal access token. This deactivates your old token immediately, so update your token file in every place you use it, including notebooks on cloud platforms.
