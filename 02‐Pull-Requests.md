# Create first Branch and first PR (onboarding)

Familiarize yourself with the basic usage of Git and make your first contribution to the project without affecting the rest of the team.


### 1\. Create a branch from `develop`

Open the terminal inside the cloned project and run:

`git checkout develop`

`git checkout -b feature/<your-name>-onboarding`

Replace `<your-name>` with something identifiable.

* * *

### 2\. Edit the `contributors.md` file

📍 Go to the root folder of the project and open the `contributors.md` file.     
Add your full name at the end of the list, following the same format as the existing entries.

* * *

### 3\. Save and push your changes

`git add contributors.md`

`git commit -m "Add <your-name> to contributors.md"`

`git push origin feature/<your-name>-onboarding`

* * *

### 4\. Open your Pull Request (PR)

Go to GitHub and open a new PR from your feature branch to `develop`.

✅ Use the following format for the title:

`chore(contributors): add <your-name> to contributors.md (#taigaTaskId)`

Example:

`chore(contributors): add Alex Garcia to contributors.md (#102)`

📝 **Important:**

Add a short description to your PR explaining the purpose. For example:

> Added Alex Garcia to the contributor’s list as part of the onboarding process.

This helps reviewers understand the context and confirms that you’re following the onboarding flow correctly.

🔍 **Tip:**

You can check previously merged PRs for inspiration on structure and tone. Look for closed PRs titled like `chore(contributors): add ...` in the repository history.


# PR Workflow

Follow the correct process to ensure that your tasks are visible, reviewable, and validated by the tech team.                    
This applies to **any contribution**, whether during onboarding or regular sprint work.


### 1\. 📝 Create (if needed) or Locate Your Task in Taiga

* **If you’re already in a sprint**: Use the user story tasks you created at the beginning of the sprint.
* **If you’re in the onboarding phase:** You need to create a new specific task:
* Go to the current sprint in Taiga
* Click `+` in the column:

![](https://media-protected.taiga.io/attachments/3/7/0/3/728d2393a5d8620548d922c156fd6ec64d2b57d468c8f501ca4aee6d8acd/image.png?token=aWYvPw%3AlNMJ0jvnz6yecNTXpj_wT6G2y1izJO9E4k22neNpxCtrXkuwECoSoy_qkiuLkSJwtLMLlwomPcA_IQJdIIXqgA#_taiga-refresh=wikipage:4213724)

* Add title:
* `Add <your-name> to contributors.md` for **onboarding**
* Description of the task objective as functional as possible (someone who is not technically qualified should be able to understand the objective of the task)
* Add a complete description within the task. It should specify the functional objective of the task, and what technical changes you commit to implementing and submitting at the end of the sprint.
* Assign it to yourself

### 2\. 🛠️ Move the Task Through the Taiga Workflow

Use the following statuses at each stage of your task’s lifecycle:

| **Task Status** | **When to Use It** |
| --- | --- |
| Nueva | The task is being defined. The objective, changes to be implemented, etc. are being detailed. |
| En Curso | When you start working on the task. |
| Lista para testear | When your PR is pending review by a colleague. They will review the PR checklist document. |
| Lista para validar | After at least one peer has approved the PR, it will be ready for validation by the mentor or technical lead. |
| Lista para desplegar | \- **Frontend**: It does not go through this column since when the PR is merged into develop it is automatically deployed to development via CI/CD. - **Backend**: Necessary. The task its approved, but manual deployment is pending. |
| Hecha | After the feature has been deployed and passes a smoke test in the dev environment. Check out the Taiga Wiki document "definition of done" |
| Necesita información | The task is blocked because you need help from a classmate. |

### 3\. 🔁 PR Review Workflow

* Create a PR from your feature branch to `develop`

👉 If you're in the onboarding phase, check out this specific guide to creating your first PR:

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/create-first-branch-first-pr-onboarding) 

✅Check that your PR meets the necessary requirements indicated at:

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/pr-review-checklist) 

Note: This checklist is not currently applicable for onboarding, but it's a good idea to familiarize yourself with it for when you have a PR within the sprint.

* Share your PR:
* If you know who’s available, assign them directly on GitHub
* Otherwise, share the link in the appropriate Discord thread:

`#PR Notifications FrontEnd`

`#PR Notifications Backend`

* Reviewers may take up to 1 day. If no response, notify your mentor.
* Apply any requested changes.
* Once your mentor approves it, merge the PR!

# PR Review Checklist 

This checklist should be used by the person reviewing a pull request before approving it.          
The goal is to ensure the submitted code is clean, maintainable, and functionally correct, and that it aligns with the user story defined at the beginning of the sprint.

🧩 Even if you're not the mentor, your review is key to the project's quality and to collective learning.          
💡 Reviewing PRs is also a great way to learn. The more you review, the better your own code becomes.

* * *

### ✅ 1. 🎯 Purpose & Documentation

**The PR must have a clear, focused goal and be well documented.**

#### 🎯 Purpose

* The PR has a specific objective, aligned with the Taiga user story
* It doesn’t include unrelated changes ("while I was here, I also...")
* If the story is large, the PR is part of a well-structured split into smaller parts
* It doesn’t mix features, fixes, and refactors
* Includes the PR author self-assessment (see end)

#### 📝 Documentation

**1- The PR title is concise and clearly describes the change**          
➡️ Use this format: `type(module): short description (#taskNumberTaiga)`

✅ Examples:

```plaintext
feat(challenge): allow adding favorites (#145)
fix(auth): prevent JWT error on token expiration (#212)
chore(contributors): add Alex Garcia to contributors.yml (#101)
```

**2-**📌 **If splitting the task into mini PRs**, prepend the PR number:          
`PR 1/3 - feat(challenge): create POST /favorites/{challengeId} (#145)`

**3-**📚 **PR type reference:**

| Type | When to use it | Example |
| --- | --- | --- |
| feat | For new features or functionality | feat(user): add registration form |
| fix | For bug fixes | fix(login): handle invalid credentials |
| refactor | Internal code changes (no behavior) | refactor(user): extract logic |
| chore | Config, scripts, non-functional tasks | chore(deps): update ESLint config |
| docs | Changes to documentation | docs(readme): fix broken link |
| test | Adding or updating tests | test(user): add unit tests |

**4- 🧷 Naming Conventions: PR Title vs Branch Name**

* PR title must follow the format above
* Branch name should be clear, functional, and preferably include the Taiga task number

**Recommended branch name examples:**

`feat/taskNumberTaiga-registration-form`

`fix/taskNumberTaiga-token-expiration`

`chore/taskNumberTaiga-update-eslint-config`

📌 **If the user story is split into multiple PRs**, it is recommended to reflect the same numbering in the branch name for clarity and consistency between title and branch.

✅ **Examples**:

```plaintext
feat/taskNumberTaiga/1-form-ui
feat/taskNumberTaiga/2-api-integration
```

📌 These match the PR titles:

`PR 1/2 - feat(user): create registration form UI (#taskNumberTaiga)`       
`PR 2/2 - feat(user): connect registration form to API (#taskNumberTaiga)`

**5- The description explains what, why, and how**

**6- Linked to the correct Taiga user story**

**7- Includes test instructions, if needed**

**8- UI changes include screenshots or gifs**

**9- Review comments are addressed and marked as resolved appropriately**

⚠️ **Note on manual testing:**

> Manual testing should be done by the author of the PR.                                                 
> However, the reviewer is encouraged to test it locally if the change is complex, has significant functional impact, or if the description isn’t enough to fully understand the behavior.

⚠️ **Note on large endpoints:**

**📏 PR Size Recommendation (LOC & Files Changed)**

To make reviews faster, clearer, and easier for all teammates:

✅ The PR should **ideally not exceed ~350 LOC** (lines of code added + removed).

✅ The PR should **affect no more than 7 files**, unless strictly necessary.

![](https://media-protected.taiga.io/attachments/6/8/e/6/8cebe79b843677f642db63a2c63a0953cb7946933515887abb9b573ba1ef/image.png?token=aWYwGw%3AKqgOLwuHt9hf-b0QUtEFPgjyE7xE-LWIN0r6kNXfyT7oN2G4mRKcMiaoILWZHQzUH6iUlbmdS43jpYu8Xiv1xg#_taiga-refresh=wikipage:4230681)

ℹ️ _These are guidelines, not strict limits. Exceeding them is acceptable if the logic is cohesive and the code is clean — but be ready to justify it in the PR description_

📌 If the PR is too large:

Split it into **stacked PRs** (e.g., `PR 1/2`, `PR 2/2`).

Or break it down into smaller, functional changes that align with the user story.

* * *

### ✅ 2. 🔍 Code Quality & Best Practices

* The code follows best practices for the language (Java / Angular)
* Code is readable and easy to understand: clear naming, small focused functions, no unnecessary complexity
* Follows the project's style: indentation, structure, naming, folder organization
* No leftover debug logs (`console.log`, `System.out.println`) or temporary code
* No unnecessary comments or commented code
* No config/shared files modified without a justified reason in the PR
* **Avoids** `**@Autowired**` **in production code (**`**src/main/java**`**).** Use constructor injection instead.

#### 🔧 Sonar Checks

* The author **confirmed** SonarLint ran locally with no warnings/errors (in self-check)
* Reviewer **checked SonarCloud** analysis:
* No new issues were introduced
* Quality Gate is green
* No critical code smells, vulnerabilities or duplications
* _(Optional)_ Reviewer pulled branch and ran SonarQube if necessary

#### 📝 CHANGELOG.md

* Included **if the change impacts the end user**

➕ For: new features, bug fixes, UI or behavior changes

➖ Skip: refactors, cleanup, tests, comments

✅ Use this format: `[Type] Clear description (Taiga [#XXX], PR [#YYY])`

   📌 Examples:

               `[Added] GET endpoint to retrieve all user's bookmarked challenges (Taiga [#849], PR [#102])`

               `[Fixed] NullPointerException when retrieving empty challenge list (Taiga [#866], PR [#105])`

                `[Changed] AddChallenge endpoint now includes language image (Taiga [#763], PR [#99])`

       ✔️ Use one of the following `[Type]` values:                             
         `[Added]`, `[Changed]`, `[Fixed]`, `[Removed]`, `[Deprecated]`, `[Security]`, `[Docs]`, `[Test]`, `[Chore]`

📚 Required reference:

🔗 Follow the CHANGELOG Update and Semantic Versioning Guide to learn how to edit the file correctly and when to assign a major, minor, or patch version.

[https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version](https://tree.taiga.io/project/luisvi-ita-challenges/wiki/guidehow-to-update-changelog-version) 

* * *

### ✅ 3. ⚠️ Additional Checks for Backend Java

* Error handling follows project approach (GlobalExceptionHandler, status codes, error structure)
* No unnecessary custom exceptions
* Custom exceptions are justified in the PR
* Generic exceptions are clear and helpful
* No unused or redundant exception classes remain

* * *

### ✅ 4. ✍️ PR Author Self-check (to include in every pull request description)
--------------------------------------------------------------------------

Before requesting a review, copy and complete the following checklist in your PR description:

* [ ] I tested my changes locally and verified they work as expected
* [ ] The PR has a clear and focused purpose (only one feature, fix or refactor)
* [ ] Title, description, and changelog (if needed) are filled in correctly
* [ ] There are no leftover merge conflicts or unrelated changes from previous branches
* [ ] All automated checks (like SonarCloud) have passed
* [ ] I responded to all previous review comments and only resolved those I truly addressed
* [ ] I ran SonarLint locally on the modified files and confirmed there are no warnings or errors
