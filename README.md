# images
# 1) Generate a new key (replace email)
ssh-keygen -t ed25519 -C "dinesh3it@gmail.com" -f "$env:USERPROFILE\.ssh\id_ed25519_dineshsde"

# 2) Ensure the agent is running and add the key
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add "$env:USERPROFILE\.ssh\id_ed25519_dineshsde"

# 3) Show the public key so you can copy it to GitHub (Settings → SSH and GPG keys → New SSH key)
type "$env:USERPROFILE\.ssh\id_ed25519_dineshsde.pub"

# 4) (Optional) Restrict file permissions (Git Bash or WSL usually; PowerShell/Windows may be fine)
# In Git Bash: chmod 600 ~/.ssh/id_ed25519_dineshsde

# 1) Generate (replace email)
ssh-keygen -t ed25519 -C "your-email@example.com" -f ~/.ssh/id_ed25519_dineshsde

# 2) Start agent and add
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_dineshsde

# 3) Show pubkey for copying
cat ~/.ssh/id_ed25519_dineshsde.pub

# 4) Fix permissions
chmod 600 ~/.ssh/id_ed25519_dineshsde


git config user.name "Dinesh I"
git config user.email "dinesh3it@gmail.com"# images
# images
