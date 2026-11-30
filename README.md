# bugTracker360
An Android-based Bug Tracker application designed to manage software issue reports through local data storage, remote synchronisation, and offline support. Developed using Kotlin, Room, and Retrofit, with Git for version control.

# 1. Initialise the repository
git init

# 2. Create a feature branch
git switch -c feature/room-database

# 3. Stage and commit changes
git add .
git commit -m "Implement Room issue persistence"

# 4. Connect to the remote GitHub repository
git remote add origin https://github.com/USERNAME/bug-tracker.git

# 5. Push the feature branch
git push -u origin feature/room-database

# 6. Create a hotfix branch
git switch main
git switch -c hotfix/sync-error

# 7. Commit and push the hotfix
git add .
git commit -m "Fix issue synchronisation error"
git push -u origin hotfix/sync-error

# 8. Tag a stable release
git switch main
git tag -a v1.0 -m "Initial stable release"
git push origin v1.0

Project setup and version control workflow documented.

Document hotfix workflow
