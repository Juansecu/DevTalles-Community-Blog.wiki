<details>
    <summary>
        <strong>Table of contents</strong>
        (click to open)
    </summary>

- [Introduction](#introduction)
- [Create Migrations](#create-migrations)

    - [Example](#example)
</details>

## Introduction

In this page, you will find information about database migrations
executed by the application.

First of all, you must know that database migrations
are executed using TypeORM. This means that you may find useful
to use the TypeORM's CLI for creating, running or reverting them.

Since the application already includes the TypeORM's CLI in its dependencies,
you don't have to install it globally in your system.
Therefore, this guide will represent useful TypeORM's CLI commands
by using the `pnpx` (alternative to `npx`) command,
which must be run at the `backend` directory level.

## Create Migrations

To create database migrations, it is highly recommended
you use the TypeORM's CLI, since TypeORM processes database migrations order
by using timestamps.

You can create a database migration by using the following command:

```bash
$ pnpx typeorm migration:create ./<relative/path/to/migration/parent/folder>/<MigrationName>
```

Since migrations are located in diferent subfolders of `src`,
you will have to rename the migration file
and add the suffix `.migratgion.ts` at the end.

For more information about naming files,
[refer to the naming conventions](typeScript-code-standards#file-names).

### Example

Let's say you want to create a database migration
for inserting roles.

Therefore, you would run a command like the following one:

```bash
$ pnpx typeorm migration:create ./src/auth/migrations/InsertRolesMigration
```

As mentioned above, you will have to rename the database migration file
to add the suffix `.migration.ts` at the end of the file name.
