# Git Merge Practice — Step by Step

## 1. Create a local Git repository
Open this folder in VS Code, open Terminal, and run:

```bash
git init
git add .
git commit -m "Initial dev base"
git branch -M dev
```

## 2. Create ABC branch and add its feature

```bash
git switch -c ABC
```

Create `abc_feature.py` with:

```python
def abc_feature():
    return "Feature from ABC branch"
```

Then commit:

```bash
git add .
git commit -m "Add ABC feature"
```

## 3. Create XYZ branch and add its feature

```bash
git switch dev
git switch -c XYZ
```

Create `xyz_feature.py` with:

```python
def xyz_feature():
    return "Feature from XYZ branch"
```

Then commit:

```bash
git add .
git commit -m "Add XYZ feature"
```

## 4. Merge both branches into dev

```bash
git switch dev
git merge ABC
git merge XYZ
```

## 5. Verify the result

```bash
git log --oneline --graph --all
git status
```

You should see both `abc_feature.py` and `xyz_feature.py` in the dev branch.

Run the application:

```bash
python app.py
```

## Optional: practice the pull workflow with a remote

The `git pull origin ABC` / `git pull origin XYZ` method requires a remote named `origin`
that contains those branches. This starter exercise creates local branches only, so use
`git merge ABC` and `git merge XYZ` for this local practice.
