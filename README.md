mkdir my-first-app
cd my-first-app
git init

echo "# My First App" > README.md

git add .
git commit -m "Initial commit"

git branch -M main
git remote add origin https://github.com/007nikolai/my-first-app.git
git push -u origin main
