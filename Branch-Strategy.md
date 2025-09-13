Here you can find the branch strategy used in this project.

<details>
    <summary>
        <strong>Table of contents</strong>
        (click to open)
    </summary>

- [Branch tree structure](#branch-tree-structure)
- [Branch naming](#branch-naming)
</details>

## Branch tree structure

The branch tree structure is a way to organize branches
in a way that makes it easy to find branches and
understand their purpose.

The branch tree structure is as follows:

```bash
main # Production-ready branch
├── development # Where feature, fix, refactor, etc, branches are merged
│   ├── chore_chore-name # Chore branches
│   ├── feature_feature-name # Feature branches
│   ├── fix_fix-name # Fix branches
│   ├── refactor_refactor-name # Refactor branches
│   ├── style_style-name # Style branches
│   ├── test_test-name # Test branches
```

- `main` is the production-ready branch.
  It is the branch that is deployed to production.
- `development` is the branch where feature branches are merged.
  It is merged into `main` when the merged branches are ready to be deployed.
- `chore_chore-name` is a chore branch.
  It is merged into `development` when a chore-related commit is ready to be deployed.

    Only `CHORE` commits are allowed in this type of branch.
- `feature_feature-name` is a feature branch.
  It is merged into `development` when the feature is ready to be deployed.

    Only `ENHANCEMENT` and `FEATURE` commits are allowed in this type of branch.
- `fix_fix-name` is a fix branch.
  It is merged into `development` when the fix is ready to be deployed.

    Only `FIX` commits are allowed in this type of branch.
- `refactor_refactor-name` is a refactor branch.
  It is merged into `development` when the refactor is ready to be merged.

    Only `REFACTOR` commits are allowed in this type of branch.
- `security_security-name` is a security branch.
  It is merged into `development` when the security patch is ready to be deployed.

    Only `SECURITY` commits are allowed in this type of branch.
- `style_style-name` is a style branch.
  It is merged into `development` when the style fix is ready to be deployed.

    Only `STYLE` commits are allowed in this type of branch.
- `test_test-name` is a test branch.
  It is merged into `development` when the test is ready to be merged.

    Only `TEST` commits are allowed in this type of branch.

## Branch naming

- All branch names must be in [kebab case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#kebab-case).
