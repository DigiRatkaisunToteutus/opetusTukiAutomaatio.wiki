## chatgpt generoimat ohjeet
To merge changes from a **team branch** into the **main branch** with the rules you described (protected main branch, requiring a review, and linear history), the process typically involves the following steps:

---

### **What Team Members Need to Do**
1. **Prepare the Team Branch**:
   - Ensure the team branch is up-to-date with the latest changes from the main branch.
   - Rebase the team branch onto the main branch to maintain a linear history.

2. **Push Changes for Review**:
   - Push the rebased team branch to the remote repository.
   - Open a Pull Request (PR) on GitHub to propose merging changes into the main branch.
   - Wait for a code review and approval.

3. **Merge Using the Approved Pull Request**:
   - After review and approval, merge the PR via GitHub, ensuring no merge commits are created (GitHub's "Rebase and Merge" option).

---

### **Git Commands to Use**

#### **Step 1: Update the Team Branch**
Ensure you are working with the latest version of the `main` branch.

```bash
# Switch to the main branch
git checkout main

# Pull the latest changes from the remote main branch
git pull origin main

# Switch to your team branch
git checkout team-branch

# Rebase your team branch onto the main branch
git rebase main
```

#### **Step 2: Resolve Any Conflicts**
If there are conflicts during the rebase, Git will pause and indicate which files have conflicts.

- Open the files, resolve conflicts, and mark them as resolved:
  ```bash
  git add <file_with_conflicts>
  ```

- Continue the rebase process:
  ```bash
  git rebase --continue
  ```

#### **Step 3: Push the Rebased Branch**
Push the changes to the remote repository.

```bash
# Push the rebased team branch to the remote repository
git push origin team-branch --force
```

> **Note**: Use `--force` because the rebase rewrites history, requiring a force push.

---

#### **Step 4: Open a Pull Request (PR)**
- Go to the repository on GitHub.
- Open a PR from `team-branch` into `main`.
- Include a meaningful description of the changes.
- Request a review from team members.

---

#### **Step 5: Merge the Pull Request**
After the PR is approved, merge the changes using GitHub's **Rebase and Merge** option:
1. In the PR, click the dropdown arrow on the **Merge** button.
2. Select **Rebase and Merge**.
3. Confirm the merge.

This method ensures:
- The history remains linear.
- The `main` branch is updated without introducing merge commits.

---

### **Optional Automation**
If desired, this workflow can be automated using tools like GitHub Actions to enforce rebasing or validate the linear history during PR reviews.