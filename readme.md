# **Git & GitLab Practical Assignment**

## **Introduction :**
This assignment demonstrates repository setup, branching strategy, collaboration workflow, repository mirroring, and access control using GitHub and GitLab.

---

## **Part 1: GitHub Tasks**

**Subtask 1: Repository Setup**
- Create two repositories on GitHub:
- One Public repository

![](./img/img-1.png)

![](./img/img-2.png)

- One Private repository

![](./img/img-3.png)

![](./img/img-4.png)

---

**Subtask 2: Local Development**
- Clone both repositories on local machine using HTTPS.
- In the private repository:
- Create a branch named dev
- Adde files: index.html
- Made at least two commits
- Push the dev branch to GitHub

![](./img/img-5.png)

---

**Subtask 3: Collaboration Workflow**
- Create a Pull Request (PR) on GitHub to merge

![](./img/img-6.png)

![](./img/img-7.png)

- Reviewe and merge the PR
- Verify that changes were successfully reflected in the main branch

![](./img/img-8.png)

---

## **Part 2: GitLab Tasks**
**Subtask 4: GitLab Repository Setup**
- Create a private repository on GitLab
- Clone the repository using SSH

![](./img/img-9.png)

---

**Subtask 5: Repository Mirroring**
- Configure GitHub private repository as a mirror of the GitLab repository.
- Generate a Personal Access Token (PAT) on GitHub:

![](./img/img-10.png)

- Add the GitHub repository as a mirror in GitLab
- Add GitHub repository URL using the format:

![](./img/img-11.png)

- Enable Push Mirroring from GitLab to GitHub.
- Push changes to GitLab and verified that the changes were automatically reflected in the GitHub repository.

![](./img/img-12.png)

![](./img/img-13.png)

---

**Subtask 6: Access Control**
- Invite a user to the GitLab private repository
- Assign the Guest role initially:

![](./img/img-14.png)

- Change the role to Developer:

![](./img/img-15.png)

- User was able to push a file successfully
- This verify proper access control and role-based permissions in GitLab

![](./img/img-16.png)

![](./img/img-17.png)

---

## **Conclusion**
This assignment demonstrates:
- GitHub branching and PR workflow
- GitLab repository setup using SSH
- Repository mirroring between GitLab and GitHub
- Access control using GitLab roles (Guest vs Developer)