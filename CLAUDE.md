# CLAUDE.md

## Project Overview

Udacity Full Stack Web Developer Nanodegree VM — provides a Vagrant-based virtual machine and starter code for three course projects: a forum app, a Swiss-system tournament, and a catalog app.

## Repository Structure

```
vagrant/               # Main project directory (shared as /vagrant inside VM)
  catalog/             # Catalog project (empty starter)
  forum/               # Forum web app (Flask + PostgreSQL)
    forum.py           # Flask web server
    forumdb.py         # Database module (starter)
    forum.sql          # SQL schema
    solution/          # Reference solutions (progressive steps)
  tournament/          # Swiss-system tournament project
    tournament.py      # Tournament logic (starter)
    tournament.sql     # SQL schema (starter)
    tournament_test.py # Test suite
Vagrantfile            # VM provisioning config (Ubuntu 16.04)
```

## Tech Stack

- **Python** (2 & 3), **Flask**, **PostgreSQL**, **psycopg2**
- **Vagrant** + **VirtualBox** for VM management
- Additional libs provisioned in VM: bleach, oauth2client, redis, sqlalchemy

## Common Commands

```bash
# VM management (run from vagrant/ directory)
vagrant up              # Start and provision the VM
vagrant ssh             # SSH into VM
vagrant halt            # Stop the VM

# Inside VM — Forum app
cd /vagrant/forum
psql forum -f forum.sql # Initialize forum DB schema
python forum.py         # Run Flask app on port 8000

# Inside VM — Tournament project
cd /vagrant/tournament
python tournament_test.py  # Run tournament tests

# Database
psql                    # PostgreSQL CLI
```

## Code Conventions

- 2-space indentation in Python files
- `snake_case` for functions (e.g., `registerPlayer`, `get_posts`)
- Google-style docstrings on functions
- Use parameterized queries (`execute("...%s...", (param,))`) — never string formatting for SQL
- HTML sanitization via `bleach.clean()`

## Ports Forwarded

| Host Port | Guest Port | Service       |
|-----------|------------|---------------|
| 8000      | 8000       | Forum app     |
| 8080      | 8080       | General use   |
| 5000      | 5000       | General use   |

## Notes

- No CI/CD, linting, or type checking configured — this is an educational project
- The forum `solution/` directory shows a progression from vulnerable to secure code (SQL injection prevention)
- Files in `vagrant/` are shared between host and VM; database data lives only inside the VM
