# Rule Engine

A small rule engine built with Django and Django REST Framework. It parses a rule string such as
`((age > 30 AND department = 'Sales') OR (salary >= 50000))` into an abstract syntax tree (AST), stores the tree
in the database, and evaluates it against a JSON record. Rules can also be combined into a new rule.

## How it works

- **Parsing:** [`rulesparser.py`](zeotap1/rulevalidate/rulesparser.py) tokenizes the rule string and builds a
  binary tree. Leaf nodes (`operand`) hold a field, a comparison (`>`, `<`, `=`, `>=`, `<=`) and a typed value.
  Inner nodes (`operator`) hold `AND` or `OR`.
- **Storage:** each tree node is a row in the `Node` model, linked to its children by foreign keys. A `Rule`
  points to its root node ([`models.py`](zeotap1/rulevalidate/models.py)).
- **Evaluation:** the tree is walked recursively against the input record. A missing field or a type mismatch
  (for example, comparing a string with a number) returns a `400` error instead of a wrong answer.
- **Combining:** several stored rules are joined under a chain of `AND` nodes into a new rule.

## API

All endpoints take and return JSON. Interactive Swagger docs are served at `/docs/`, and a simple web page at `/`.

| Method | Endpoint | Body |
| --- | --- | --- |
| `POST` | `/api/rules/create_rule/` | `{"name": "...", "rule_string": "...", "description": "..."}` |
| `POST` | `/api/rules/evaluate_rule/` | `{"rule_id": 1, "data": {"age": 35, "department": "Sales"}}` |
| `POST` | `/api/rules/combine_rules/` | `{"name": "...", "rule_ids": [1, 2]}` |
| `GET` | `/api/rules/` | List the stored rules |

Example:

```bash
curl -X POST localhost:8000/api/rules/create_rule/ -H 'Content-Type: application/json' \
  -d '{"name": "senior_sales", "rule_string": "((age > 30) AND (department = '"'"'Sales'"'"'))"}'

curl -X POST localhost:8000/api/rules/evaluate_rule/ -H 'Content-Type: application/json' \
  -d '{"rule_id": 1, "data": {"age": 35, "department": "Sales"}}'
# {"result": true}
```

## Run it locally

1. Install Python 3.10 or newer.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create the database and start the server:
   ```bash
   cd zeotap1
   python manage.py migrate
   python manage.py runserver
   ```
4. Open http://localhost:8000/ or http://localhost:8000/docs/.

The project uses SQLite by default. `settings.py` also contains a PostgreSQL configuration that reads its password
from a `PASSWORD` variable in `zeotap1/.env` (see [`.env.example`](zeotap1/.env.example)), but the SQLite block
after it takes precedence.

## Limitations

- Compound conditions must be wrapped in parentheses, for example `((a > 1) AND (b < 2))`.
- `combine_rules` always joins with `AND`.
- There are no automated tests yet.
- `DEBUG` is on and the secret key is a development key, so this is not set up for production.

## Tech stack

Python, Django 5.1, Django REST Framework, drf-yasg (Swagger), SQLite or PostgreSQL.
