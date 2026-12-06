# DevOps CI/CD Practical – GitHub Actions

A beginner-friendly Python project demonstrating automated testing with GitHub Actions.

## Project structure

```text
DevOps-CI-CD/
├── app.py
├── test_app.py
├── README.md
└── .github/
    └── workflows/
        └── python-test.yml
```

## Requirements

- Python 3.10 or newer
- Git
- A GitHub account

## Run locally

Open a terminal in this folder and run:

```bash
python app.py
python -m unittest -v test_app.py
```

Both unit tests should pass.

## Run with GitHub Actions

1. Create a new GitHub repository named `DevOps-CI-CD`.
2. Open a terminal in this project folder.
3. Run the following commands, replacing `YOUR_USERNAME` with your GitHub username:

```bash
git init
git add .
git commit -m "Initial DevOps CI/CD project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/DevOps-CI-CD.git
git push -u origin main
```

4. Open your repository on GitHub and select the **Actions** tab.
5. Open **Python Application CI** to see the workflow run.
6. Future pushes to `main` will automatically trigger the tests.

## Expected result

The GitHub Actions job should complete successfully with a green check mark when both tests pass.

Note: The workflow runs on GitHub after you upload the project. It has not been run against your GitHub account from this ZIP.
