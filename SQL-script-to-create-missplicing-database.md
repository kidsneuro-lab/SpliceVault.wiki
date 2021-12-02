```shell
export DB_HOST=localhost # Replace with remote DB hostname/IP address if setting up remote DB

psql \
  -h $DB_HOST \
  -p 5432 \
  -U postgres
```

```sql
-- Best practices based on https://aws.amazon.com/blogs/database/managing-postgresql-users-and-roles/

-- Create database missplicing

CREATE DATABASE missplicing;

\c missplicing;

CREATE SCHEMA misspl_app;

-- Remove permissions on PUBLIC

REVOKE CREATE ON SCHEMA public FROM PUBLIC;

REVOKE ALL ON DATABASE missplicing FROM PUBLIC;

-- Create read only role

CREATE ROLE readonly;

GRANT CONNECT ON DATABASE missplicing TO readonly;

GRANT USAGE ON SCHEMA misspl_app TO readonly;

ALTER DEFAULT PRIVILEGES IN SCHEMA misspl_app GRANT SELECT ON TABLES TO readonly;

-- Create read write role

CREATE ROLE readwrite;

GRANT CONNECT ON DATABASE missplicing TO readwrite;

GRANT USAGE ON SCHEMA misspl_app TO readwrite;

GRANT CREATE ON SCHEMA misspl_app TO readwrite;

ALTER DEFAULT PRIVILEGES IN SCHEMA misspl_app GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO readwrite;

GRANT USAGE ON ALL SEQUENCES IN SCHEMA misspl_app TO readwrite;

ALTER DEFAULT PRIVILEGES IN SCHEMA misspl_app GRANT USAGE ON SEQUENCES TO readwrite;

-- Create read/write user

CREATE USER misspl_owner WITH PASSWORD 'misspl_owner';
GRANT readwrite to misspl_owner;

CREATE USER misspl_user WITH PASSWORD 'misspl_user';
GRANT readonly to misspl_user;

-- Set default search path

ALTER ROLE readwrite SET search_path TO misspl_app, public;
ALTER ROLE readonly SET search_path TO misspl_app, public;
```

```shell
psql \
  -h $DB_HOST \
  -p 5432 \
  -U misspl_owner \
  -d missplicing
```

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE readwrite IN SCHEMA misspl_app GRANT SELECT ON TABLES TO readonly;
```