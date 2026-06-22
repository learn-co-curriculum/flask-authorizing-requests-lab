# Flask Authorizing Requests Lab

## Overview

This project demonstrates session-based authorization in a Flask REST API. Users can browse public articles, while member-only content is restricted to authenticated users.

## Features

* User login and logout functionality
* Session-based authentication
* Public article index and detail routes
* Member-only article index route
* Member-only article detail route
* Authorization checks using Flask sessions
* Marshmallow serialization for API responses

## Routes

### Public Routes

| Method | Endpoint         | Description             |
| ------ | ---------------- | ----------------------- |
| GET    | `/articles`      | View all articles       |
| GET    | `/articles/<id>` | View a specific article |
| POST   | `/login`         | Log in a user           |
| DELETE | `/logout`        | Log out a user          |
| GET    | `/check_session` | Verify active session   |

### Member Routes

| Method | Endpoint                      | Description                |
| ------ | ----------------------------- | -------------------------- |
| GET    | `/members_only_articles`      | View member-only articles  |
| GET    | `/members_only_articles/<id>` | View a member-only article |

## Authorization Logic

Authenticated users are identified through a stored `user_id` in the Flask session.

Protected routes:

```python
if not session.get("user_id"):
    return {"message": "Unauthorized"}, 401
```

Only authenticated users may access member-only content.

## Testing

Run the test suite:

```bash
pipenv run python -m pytest
```

Expected result:

```text
3 passed
```

## Technologies Used

* Flask
* Flask-RESTful
* Flask-SQLAlchemy
* Flask-Migrate
* Marshmallow
* Faker
* Pytest
* SQLite

