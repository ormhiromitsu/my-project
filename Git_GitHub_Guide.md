# Git & GitHub Usage Guide (Simplified)

This guide summarizes the basic steps for using Git and GitHub.

## 1. Git service flow (local work)

Git is a tool for recording the history of file changes.

1.  Stage file changes
2.      ```bash
3.      git add <filename>  # Specific file
4.      git add .            # All changed files
5.      ```
6.  2.  Record (commit) changes
    3.      ```bash
    4.      git commit -m "Message for changes"
    5.      ```
  
    6.  ## 2. Collaboration with GitHub (online work)
  
    7.  GitHub is a service for managing and sharing Git history in the cloud.
  
    8.  1.  Send local changes to GitHub (push)
        2.      ```bash
        3.      git push origin main
        4.      ```
        5.  2.  Import the latest status of GitHub locally (pull)
            3.      ```bash
            4.      git pull origin main
            5.      ```
          
            6.  ## 3. Frequently used convenient commands
          
            7.  | Command | Content |
            8.  | :--- | :--- |
            9.  | `git status` | Check current change status |
            10.  | `git log` | See past commit history |
            11.  | `git branch` | Check/create branch (branching of work) |
          
            12.  ## 4. Benefits of using GitHub
            13.  - **Backup**: Even if your PC breaks, the code remains.
                 - - **Sharing**: Share and collaborate on code with team members.
                   - - **History Management**: Easily "return to yesterday's state."
                    
                     - ## 5. GitHub Collaboration Steps (First Time)
                    
                     - This is the procedure when uploading a newly created project to GitHub.
                    
                     - 1.  Create a repository on GitHub
                       2.      - Log in to [GitHub](https://github.com/).
                       3.      - Select "New repository" from the "+" in the upper right.
                       4.      - Enter the Repository name and press the "Create repository" button.
                      
                       5.  2.  Register remote URL
                           3.      Copy the `https://github.com/Username/RepositoryName.git` displayed on the GitHub screen and execute it in your local terminal:
                           4.      ```bash
                           5.      git remote add origin <URL copied>
                           6.      ```
                         
                           7.  3.  Organize main branch name
                               4.      ```bash
                               5.      git branch -M main
                               6.      ```
                             
                               7.  4.  Upload (push) to GitHub
                                   5.      ```bash
                                   6.      git push -u origin main
                                   7.      ```
