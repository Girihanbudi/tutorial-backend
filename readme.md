### Setup:

Create virtual environment (isolasi package by project):

```
python -m venv venv
```

Activate virtual env (mengaktifkan virtual env di cmd):

```
.\venv\Scripts\Activate
```

Upgrade pip version (optional: upgrade pip version):

```
pip install --upgrade pip
```

Install list package:

```
pip install -r requirements.txt
```

Capture installations (listing semua package yang sudah diinstall):

```
pip freeze > requirements.txt
```

## Git Command

Git commit message best practice:

https://www.conventionalcommits.org/en/v1.0.0/

#### cmd:

Note: local (git di pc kita), remote (git di server: gitlab/github)

* git init -> inisialisasi git
* .gitignore -> list folder/file yang di untrack (changes untrack)
* remote -> git remote server (contoh: github, bitbucket, gitlab)
* stage -> list file yang ready di commit
* pull -> mendownload commit terbaru dari remote
* push -> push ke remote
* stash -> menyimpang umcommited changes

#### Project Collaboration

Branch umum:

* production atau main (tahap real user)
* staging atau dev -> disebut Sandbox (tahap develop)

single repo:

1. create branch (misal feature-a)
2. merge n push (staging) atau lewat pull request n code review
3. ok ? merge (production)

fork repo (project open source/ project skala besar):

1. fork repo
2. create branch (misal feature-a)
3. pull request
4. code review
5. merge staging / production

### Fast Api

Run Project:

```
fastapi dev main.py
```

## Project layout

```
app/
  api/
    deps.py
    routers/
      hello.py
      items.py
  core/
  schemas/
  services/
  db/
  utils/
  main.py
main.py  # thin wrapper to app.main:app
tests/
```
