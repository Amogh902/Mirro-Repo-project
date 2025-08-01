# 🔄 GitLab to GitHub Mirror Repo Project

This project demonstrates how to **mirror a GitLab repository to GitHub** using the GitLab **GUI interface**. It ensures that any changes pushed to GitLab are automatically reflected on GitHub.

---

## 📌 Objective

To set up one-way mirroring from **GitLab (primary)** to **GitHub (secondary)**, enabling redundancy, easier collaboration, and public code availability.

---

## 🚀 Steps Followed

### 1. Created a GitHub Repository
- Navigated to [GitHub](https://github.com/)
- Created a **new, empty repository** with no README, license, or `.gitignore`
![](/img/ss-1.png)

### 2. Generated a GitHub Personal Access Token (PAT)
- Went to **GitHub > Settings > Developer Settings > Personal Access Tokens**
- Chose **"Classic" token**
- Granted **all permissions** (recommended for full repo access)
- Copied the token securely (used as the password later)

![](/img/ss-2.png)

### 3. Configured Mirror on GitLab
- Opened the **GitLab project**
- Went to **Repository > Mirroring Repositories**
- In the "Mirror a repository" section:
  - **Git repository URL**: `https://github.com/your-username/your-repo.git`
  - **Username**: your GitHub username
  - **Password**: the GitHub PAT (not your GitHub password)
- Checked **"Mirror direction: Push"**
- Clicked **"Mirror repository"**

![](/img/ss-3.png)

![](/img/ss-4.png)

### 4. Testing the Mirror
- Pushed a commit to GitLab
- Verified the same commit appears on GitHub

![](/img/ss-5.png)

![](/img/ss-6.png)

---

## 🔎 Notes

- Mirroring is **one-way** (GitLab → GitHub).
- GitHub repository must be **empty** for successful mirroring.
- GitLab uses the PAT in place of your GitHub password for authentication.
- Future GitLab pushes are automatically synced to GitHub.

---

