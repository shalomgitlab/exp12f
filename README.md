mkdir experiment12
cd experiment12
git init

vi marks.txt
# Press i and type:
# Mark1 = 80
# Mark2 = 70
# Mark3 = 90
# Total = Mark1 + Mark2 + Mark3
# Press Esc, type :wq and press Enter

git add marks.txt
git commit -m "Created marks calculation program"

vi marks.txt
# Press G, then o
# Type: Average = Total / 3
# Press Esc, type :wq and press Enter

git add marks.txt
git commit -m "Added average marks calculation"

vi marks.txt
# Press G, then o
# Change the Total line to:
# Total = Mark1 - Mark2 - Mark3
# Press Esc, type :wq and press Enter

git add marks.txt
git commit -m "Modified marks calculation"

# Display commit history
git log --oneline

# Display latest commit details
git show HEAD

# Revert the incorrect commit
git revert --no-edit HEAD

# Verify the corrected file
vi marks.txt

# Verify commit history
git log --oneline
