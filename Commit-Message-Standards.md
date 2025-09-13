Here you will find the commit message standards
that must be followed in order to contribute to this project.

<details>
    <summary>
        <strong>Table of contents</strong>
        (click to open)
    </summary>

- [Main repository (source code repository)](#main-repository-source-code-repository)
- [Wiki repository](#wiki-repository)
</details>

## Main repository (source code repository)

1. First line must have the following structure:

    ```
    <type> - <commit description>
    ```

    - `<type>`:

        Must be any of the following:

        - **`CHORE`:**

            Used to clarify that some chore-related
            changes were applied to the project.

            **E.g:** `CHORE - Update dependencies`

        - **`DOCS`:**

            Used to clarify that some documentation
            of the project was added or updated.

            This may include (but not limited to) updates to `README.md` file.

        - **`ENHANCEMENT`:**

            Used to clarify that some improvements
            were applied to existent functionality.

            **E.g:** `ENHANCEMENT - Add user verification through email`

        - **`FEATURE`:**

            Used to clarify that new specific functionality was added.

            **E.g:** `FEATURE - Add view to register`

        - **`FIX`:**

            Used to clarify that an introduced bug
            in any of functionality or enhancement was fixed.

            **E.g:** `FIX - Animations of Chloe for the character design step`

        - **`GITIGNORE`:**

            Used to clarify that some changes were applied
            to the `.gitignore` file.

            **E.g:** `GITIGNORE - Add .env file`

        - **`MERGE`:**

            Used to clarify that a merge of external
            or internal branches was applied.

            **E.g:** `MERGE - Pull request #6`

        - **`REFACTOR`:**

            Used to clarify that some changes were applied
            to the project's codebase in order to improve
            its readability, maintainability, etc.

            **E.g:** `REFACTOR - Improve code readability`

        - **`SECURITY`:**

            Used to clarify that the committed changes are security-related.

            This may include patches to security issues
            or updates of vulnerable dependencies.

        - **`STYLE`:**

            Used to clarify that some changes were applied
            to the project's codebase in order to improve
            its style.

            **E.g:** `STYLE - Add missing semicolons`

        - **`TEST`:**

            Used to clarify that some tests were added,
            updated or removed.

            **E.g:** `TEST - Add unit tests for the user model`

    - `<commit description>`:

        A capitalized, short (50 characters or fewer) summary
        of the committed changes. Cannot include verbs in past tense.

## Wiki repository

1. First line must have the following structure:

    ```
    <type> - <commit description>
    ```

    - `<type>`:

        Must be any of the following:

        - **`CREATE`:**

            Used to clarify that a new page was added to the wiki.

            **E.g:** `CREATE - Add TypeScript Code Standards page`

        - **`DELETE`:**

            Used to clarify that an existent page was deleted from the wiki.

            **E.g:** `DELETE - Remove TypeScript Code Standards page`

        - **`FIX`:**

            Used to clarify that an introduced bug
            in any of wiki pages was fixed.

            **E.g:** `FIX - Fix typo in TypeScript Code Standards page`

        - **`UPDATE`:**

            Used to clarify that an existent page was updated.

            **E.g:** `UPDATE - Add rules for declaring types for objects with unknown properties`

    - `<commit description>`:

        A capitalized, short (50 characters or fewer) summary
        of the committed changes. Cannot include verbs in past tense.
