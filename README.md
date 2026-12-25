# CNAP · Community discussion board

A Flask course project for publishing posts under tags, searching discussions and following other users. SQLite stores users, profiles and posts. bcrypt handles password hashing.

## Local setup

Use Python 3 and install the dependencies in a virtual environment.

```sh
python -m pip install -r requirements.txt
python app.py
```

**Database required.** Restore a compatible development copy of `CNAP-FinalProject.db` in the repository root before using the site. The repository has no migration or schema script. An empty database cannot serve the feed. Use only synthetic accounts. The default session key is ephemeral. Set `FLASK_SECRET_KEY` in the environment for stable sessions.

## Walkthrough

Open the local Flask URL, register and sign in. Pick a tag, create a post and open its detail page to comment. Try a second account to check follows and likes.

[app.py](app.py) contains routes and SQL. [templates](templates) contains server-rendered pages and [static](static) holds CSS and browser scripts. See the [standalone interface prototype](https://github.com/che0124/CNAP-project-frontend) to explore the layout without a database.
