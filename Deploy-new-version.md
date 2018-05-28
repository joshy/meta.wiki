# Code
1. Make changes
1. Summarize changes in CHANGELOG.md
1. Change version in app.py
1. Commit version 
1. Tag version (e.g. `git tag -a v2.2.0 -m "whatever ..."`)
1. Push Tags (`git push --tags`)

# Update on server
1. Git pull
1. Change config (if needed)
1. sudo systemctl restart meta

# QA Test
1. Test search
1. Test download
