# EPCIS-GitHub-Git

## Installations Needed:
- Terminal
- Git

## Steps:

1. Open "Git Bash" or Terminal
2. [Do not include the **curly bracket** and change the contents inside with your own]
   ```bash
   git config --global user.name {Your Name}
   ``` 
3. [Do not include the **curly bracket** and change the contents inside with your own]
   ```bash
   git config --global user.email {Your@email.com}
   ```
4. [Do not include the **curly bracket** and change the contents inside with your own]
   ```bash
   git config --global init.defaultBranch main
   ```
## Creating your SSH key

1. Open "Git Bash"
2. Start key agent by typing
   ```bash
   eval "$(ssh-agent -s)"
   ```
3. Create SSH Key, [Do not include the **curly bracket** and change the contents inside with your own]
   ```bash
   ssh-keygen -t ed25519 -C {youremail@example.com}
   ``` 
4. Show SSH key by typing
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
5. Copy SSH key
5. Go to GitHub and add the SSH key in your account settings
6. Go back to "Git Bash" and type this to confirm your SSH key was added
   ```bash
   ssh -T git@github.com
   ```
