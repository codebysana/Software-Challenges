# Results: challenge 1, part 1

Fill this in after the tests pass and you have found the fault. Delete the lines in angle brackets.

## The table after my migration

Output of `docker compose exec db psql -U errand -d errand -c "\d tasks"`:

``````text
Table "public.tasks"
   Column   |           Type           | Collation | Nullable |           Default            
------------+--------------------------+-----------+----------+------------------------------
 id         | integer                  |           | not null | generated always as identity
 owner_id   | integer                  |           | not null |
 title      | text                     |           | not null |
 due_at     | timestamp with time zone |           |          |
 status     | text                     |           | not null | 'open'::text
 created_at | timestamp with time zone |           | not null | now()
 priority   | text                     |           | not null | 'normal'::text
Indexes:
    "tasks_pkey" PRIMARY KEY, btree (id)
Check constraints:
    "tasks_priority_check" CHECK (priority = ANY (ARRAY['low'::text, 'normal'::text, 'high'::text]))
    "tasks_status_check" CHECK (status = ANY (ARRAY['open'::text, 'done'::text]))
Foreign-key constraints:
    "tasks_owner_id_fkey" FOREIGN KEY (owner_id) REFERENCES users(id)
```

## The tests

The summary lines of a passing `node --env-file=.env --test` (the lines that start with `tests`, `pass` and `fail`):

```
tests 27
pass 27
fail 0
```

The message of the test that failed when I added `passwordHash` on purpose:

```
✖ the profile has exactly id and email (13.2463ms)
  AssertionError [ERR_ASSERTION]: an internal field reached GET /profile
  + actual - expected
    [
      'email',
      'id',
  +   'passwordHash'
    ]

tests 27
pass 25
fail 2
```

## The fault in drill 1

My guess before I opened any file:

I thought the controller might be returning the entire user object in the response.

The hints I used (none, 1, 2 or 3):

I didn't use any of the course hints.

My fault line, in this order: the symptom, my first hypothesis, the evidence, the cause, the minutes:

The /profile endpoint was returning sensitive user information. My first guess was that the controller was sending the full user object. I checked the repository, service and response shape. The response shape was already safe, but the controller used res.json(user) instead of toUserResponse(user). It took me around 15–20 minutes to find the issue.