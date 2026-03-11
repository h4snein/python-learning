# 🌐 Project 04 — GitLab API Client

> Your first project that communicates with an external service over the internet. You'll use the `requests` library to call the GitLab API and list a user's projects. This is how real automation and integrations are built.

---

## 🎯 What You'll Build

A Python script that:
- Connects to the GitLab REST API
- Fetches all public projects for a given username
- Lists project names, descriptions, and star counts
- (Stretch) Uses OOP to wrap the API calls in a clean class

**Example output:**
```
Projects for gitlab-user 'torvalds':
  1. linux         ⭐ 12,450   — Linux kernel source tree
  2. test-repo     ⭐ 3        — A test repository
  3. ...
```

---

## 📋 Concepts Used

- `pip install requests`
- `requests.get(url)` — make HTTP GET request
- `response.json()` — parse JSON response
- Looping through a list of dictionaries
- f-strings and `.get()` for safe dict access
- Classes (OOP approach)
- Error handling for network failures

---

## 🏗️ Setup

```bash
pip install requests
```

No API token needed for public GitLab data. For private repos, you'd add a `PRIVATE-TOKEN` header.

---

## ✅ Simple Solution (Procedural)

```python
# gitlab_client.py
import requests

GITLAB_API_URL = "https://gitlab.com/api/v4"


def get_user_projects(username):
    url = f"{GITLAB_API_URL}/users/{username}/projects"

    try:
        response = requests.get(url)
        response.raise_for_status()   # Raises exception if status code is 4xx/5xx
        return response.json()

    except requests.exceptions.HTTPError as e:
        print(f"HTTP Error: {e}")
        return []
    except requests.exceptions.ConnectionError:
        print("Connection failed — check your internet connection")
        return []


def display_projects(username):
    projects = get_user_projects(username)

    if not projects:
        print(f"No projects found for user '{username}'")
        return

    print(f"\nProjects for '{username}':")
    for i, project in enumerate(projects, start=1):
        name        = project.get("name", "Unknown")
        description = project.get("description") or "No description"
        stars       = project.get("star_count", 0)
        print(f"  {i}. {name} ⭐ {stars}   — {description}")


# --- MAIN ---
username = input("Enter a GitLab username: ")
display_projects(username)
```

---

## ✅ OOP Solution (Class-Based)

```python
# gitlab_client_oop.py
import requests


class GitLabClient:
    BASE_URL = "https://gitlab.com/api/v4"

    def __init__(self, private_token=None):
        self.headers = {}
        if private_token:
            self.headers["PRIVATE-TOKEN"] = private_token

    def get_user_projects(self, username):
        url = f"{self.BASE_URL}/users/{username}/projects"
        try:
            response = requests.get(url, headers=self.headers)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            print(f"API request failed: {e}")
            return []

    def display_projects(self, username):
        projects = self.get_user_projects(username)

        if not projects:
            print(f"No projects found for '{username}'")
            return

        print(f"\n📁 GitLab projects for '{username}':")
        for i, project in enumerate(projects, start=1):
            name  = project.get("name", "?")
            stars = project.get("star_count", 0)
            desc  = project.get("description") or "—"
            print(f"  {i:>3}. {name:<30} ⭐ {stars:<5}  {desc[:60]}")

    def get_project_count(self, username):
        return len(self.get_user_projects(username))


# --- MAIN ---
client = GitLabClient()
username = input("Enter a GitLab username: ")
client.display_projects(username)
print(f"\nTotal: {client.get_project_count(username)} projects")
```

---

## Understanding the API Response

Each project in the JSON response looks like:
```json
{
  "id": 12345,
  "name": "my-project",
  "description": "A cool project",
  "star_count": 42,
  "forks_count": 10,
  "visibility": "public",
  "http_url_to_repo": "https://gitlab.com/user/my-project.git",
  "last_activity_at": "2026-03-01T12:00:00.000Z"
}
```

Use `.get("key")` to safely access any field — it returns `None` instead of crashing if the key doesn't exist.

---

## 🔥 Stretch Challenges

- [ ] Sort projects by star count (highest first)
- [ ] Filter and show only projects with description
- [ ] Add a second command: look up a specific project by name
- [ ] Save output to a `.txt` or `.json` file
- [ ] Try calling a different REST API (e.g., GitHub API at `https://api.github.com/users/{username}/repos`)

---

## ✅ Completion Checklist

- [ ] Script connects to GitLab API successfully
- [ ] Projects are listed with name, stars, description
- [ ] Non-existent username handled gracefully
- [ ] Network error handled gracefully
- [ ] OOP version implemented
- [ ] At least one stretch challenge completed

---

*Previous → [[Project 03 - Inventory Spreadsheet Analyser]] | Next → [[Python Roadmap & Career Paths]]*
