In this page, you will find standards to write source code
for the **Build-A-Bearville HTTP Server's TypeScript files**,
so it is possible to have a clean, readable and maintainable source code.

<details>
    <summary>
        <strong>Table of contents</strong>
        (click to open)
    </summary>

- [Naming conventions](#naming-conventions)

    - [File names](#file-names)
    - [Class names](#class-names)
    - [Interface names](#interface-names)
    - [Type names](#type-names)
    - [Enum names](#enum-names)
    - [Decorator names](#decorator-names)
    - [Variable names](#variable-names)
    - [Property names](#property-names)
    - [Static property with permanent values (constants) names](#static-property-with-permanent-values-constants-names)
    - [Module alias names](#module-alias-names)
    - [Constant names](#constant-names)
    - [Function names](#function-names)
    - [Method names](#method-names)
    - [Parameter names](#parameter-names)
    - [Type parameter names](#type-parameter-names)
    - [Boolean names](#boolean-names)
    - [Array names](#array-names)

- [Order of statements](#order-of-statements)

    1. [Import statements](#import-statements)
    2. [Source code](#source-code)

        - [Based on classes](#based-on-classes)
        - [Not based on classes](#not-based-on-classes)

- [Rules for declaring statements](#rules-for-declaring-statements)
    
    - [Rules for import statements](#rules-for-import-statements)
    - [Rules for export statements](#rules-for-export-statements)
    - [Rules for comments](#rules-for-comments)
    - [Rules for declaring variables](#rules-for-declaring-variables)
    - [Rules for declaring arrays](#rules-for-declaring-arrays)
    - [Rules for declaring classes](#rules-for-declaring-classes)
    - [Rules for class's members](#rules-for-classs-members)
    - [Rules for declaring functions](#rules-for-declaring-functions)
    - [Rules for function/method's parameters](#rules-for-functionmethods-parameters)
    - [Rules for variable assignments](#rules-for-variable-assignments)
    - [Rules for conditional statements](#rules-for-conditional-statements)
    - [Rules for switch statements](#rules-for-switch-statements)
    - [Rules for `for` loops](#rules-for-for-loops)
    - [Rules for throwing errors](#rules-for-throwing-errors)
    - [Rules for returning values](#rules-for-returning-values)
    - [Rules for blocks](#rules-for-blocks)

- [Type system](#type-system)

    - [Rules for specifying types](#rules-for-specifying-types)
    - [Rules for type assertions](#rules-for-type-assertions)
    - [Interfaces vs. type aliases](#interfaces-vs-type-aliases)
    - [Rules for declaring types for objects with unknown properties](#rules-for-declaring-types-for-objects-with-unknown-properties)
</details>

## Naming conventions

It is not only necessary to follow a specific naming convention
for each type of statement, but also for each file.

It's also important to use descriptive names for each statement,
so it is possible to understand the purpose of each statement.

The following naming conventions must be applied for each TypeScript file.

### File names

The file names must be written in [kebab case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#kebab-case).

**Example:**

```typescript
// Good
example-file.ts

// Bad
exampleFile.ts
example_file.ts
```

### Class names

The class names must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

**Example:**

```typescript
// Good
class Example {}
class HelloWorld {}

// Bad
class example {}
class helloWorld {}
```

### Interface names

The interface names must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

By convention, the interface names must start with the letter `I`.

**Example:**

```typescript
// Good
interface IExample {}
interface IHelloWorld {}

// Bad
interface Example {}
interface HelloWorld {}
```

### Type names

The type names must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

**Example:**

```typescript
// Good
type Example = string;
type HelloWorld = string;

// Bad
type example = string;
type helloWorld = string;
```

### Enum names

The enum names must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

By convention, the enum names must start with the letter `E`.

**Example:**

```typescript
// Good
enum EExample {}
enum EHelloWorld {}

// Bad
enum Example {}
enum HelloWorld {}
```

### Decorator names

The decorator names must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

**Example:**

```typescript
// Good
@Example()
@HelloWorld()

// Bad
@example()
@helloWorld()
```

### Variable names

The variable names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
const example = 'example';
const helloWorld = 'helloWorld';
const fullName = 'fullName';

// Bad
const Example = 'example';
const HelloWorld = 'helloWorld';
const full_name = 'full_name';
```

### Property names

The property names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
class Example {
    public example = 'example';
    public helloWorld = 'helloWorld';
    public fullName = 'fullName';
}

// Bad
class Example {
    public Example = 'example';
    public HelloWorld = 'helloWorld';
    public full_name = 'full_name';
}
```

If the property is private, it must start with an underscore (`_`).

**Example:**

```typescript
// Good
class Example {
    private _example = 'example';
    private _helloWorld = 'helloWorld';
    private _fullName = 'fullName';
}

// Bad
class Example {
    private example = 'example';
    private helloWorld = 'helloWorld';
    private fullName = 'fullName';
}
```

If the property is declared with the `readonly` keyword,
it must be written in uppercase,
and the words must be separated by underscores (`_`).

**Example:**

```typescript
// Good
class Example {
    public readonly EXAMPLEple = 'example';
    public readonly HELLO_WORLD = 'helloWorld';
    public readonly FULL_NAME = 'fullName';
    
    private readonly _EXAMPLE = 'example';
}

// Bad
class Example {
    public readonly example = 'example';
    public readonly helloWorld = 'helloWorld';
    public readonly fullName = 'fullName';
    
    private readonly _example = 'example';
}
```

### Static property with permanent values (constants) names

The static property with permanent values (constants) names
must:

- Be written in uppercase.
- The words must be separated by underscores.
- Start with an underscore (`_`) if the property is private.

### Module alias names

The module alias names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
import * as example from 'example';
import * as helloWorld from 'hello-world';

// Bad
import * as Example from 'example';
import * as HelloWorld from 'hello-world';
```

### Constant names

The constant names must be written in uppercase,
and the words must be separated by underscores.

The constant can be enum members or static attributes with a permanent value.

**Example:**

```typescript
// Good
enum Example {
    EXAMPLE = 'example',
    HELLO_WORLD = 'helloWorld',
}
class Example {
    public static readonly EXAMPLE = 'example';
    public static readonly HELLO_WORLD = 'helloWorld';
}

// Bad
enum Example {
    example = 'example',
    helloWorld = 'helloWorld',
}
class Example {
    public static readonly example = 'example';
    public static readonly helloWorld = 'helloWorld';
}
```

### Function names

The function names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
function example(): void {}
function helloWorld(): void {}
function fullName(): void {}

// Bad
function Example(): void {}
function HelloWorld(): void {}
function full_name(): void {}
```

### Method names

The method names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
class Example {
    public example(): void {}
    public helloWorld(): void {}
    public fullName(): void {}
}

// Bad
class Example {
    public Example(): void {}
    public HelloWorld(): void {}
    public full_name(): void {}
}
```

### Parameter names

The parameter names must be written in [camel case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#camel-case).

**Example:**

```typescript
// Good
function greeting(
    greeting: Readonly<string>,
    fullName: Readonly<string>
): void {}

// Bad
function greeting(
    Greeting: Readonly<string>,
    FullName: Readonly<string>
): void {}
function greeting(
    greeting: Readonly<string>,
    full_name: Readonly<string>
): void {}
```

### Type parameter names

The type parameters must be written in [pascal case](https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/#pascal-case).

**Example:**

```typescript
// Good
type Example<T> = T;
type HelloWorld<T> = T;

// Bad
type Example<t> = t;
type HelloWorld<t> = t;
```

### Boolean names

By convention, the boolean names must start with the letter `is`,
`has`, `should` or `can`.

**Example:**

```typescript
// Good
const isDone = false;
const hasCars = false;
const shouldAbort = false;
const canRun = false;

// Bad
const done = false;
const cars = false;
const abort = false;
const run = false;
```

### Array names

By convention, the array names must be plural.

**Example:**

```typescript
// Good
const usernames: string[] = [];
const carColors: string[] = [];
const fruitNames: string[] = [];

// Bad
const username: string[] = [];
const carColor: string[] = [];
const fruitName: string[] = [];
```

## Order of statements

In order for having a cleaner source code,
it is necessary to manage an order of statements.
The following order applies for each TypeScript file.

1. [Import statements](#import-statements)
2. [Source code](#source-code)

### Import statements

- The import statements must be declared in the following order:

1. Node.js built-in modules
2. Third-party libraries
3. Typings
4. Enums
5. Configurations
6. Modules
7. Constants
8. Controllers
9. Middlewares
10. Filters
11. DTOs
12. Entities
13. Repositories
14. Services
15. Utilities
16. Mocks

**Example:**

```typescript
// Good
// 1. Third-party libraries
import * as cors from 'cors';
import * as express from 'express';

// 2. Project modules
import * as example from './example';
import * as helloWorld from './hello-world';


// Bad
// 1. Project modules
import * as example from './example';
import * as helloWorld from './hello-world';

// 2. Third-party libraries
import * as express from 'express';
import * as cors from 'cors';
```

- The import statements must be ordered alphabetically (by path).

    **Example:**

    ```typescript
    // Good
    // 1. Third-party libraries
    import * as cors from 'cors';
    import * as express from 'express';

    // 2. Project modules
    import * as example from './example';
    import * as helloWorld from './hello-world';
    ```

    ```typescript
    // Bad
    // 1. Third-party libraries
    import * as express from 'express';
    import * as cors from 'cors';

    // 2. Project modules
    import * as helloWorld from './hello-world';
    import * as example from './example';
    ```

- Imported members must be ordered alphabetically (by name).

    **Example:**

    ```typescript
    // Good
    import { email, username } from './user';
    ```

    ```typescript
    // Bad
    import { username, email } from './user';
    ```

- Since sometimes it could be necessary to import modules
  using CommonJS modules (e.g. import package.json),
  the import statements using CommonJS modules
  must be placed before the import statements using ECMAScript modules.

    **Example:**

    ```typescript
    // Good
    // CommonJS modules
    const packageJson = require('../package.json');

    // 1. Third-party libraries
    import * as cors from 'cors';
    import * as express from 'express';

    // 2. Project modules
    import * as example from './example';
    import * as helloWorld from './hello-world';

    // 3. CommonJS modules
    import * as packageJson from '../package.json';
    ```

    ```typescript
    // Bad
    // 1. Third-party libraries
    import * as cors from 'cors';
    import * as express from 'express';

    // 2. Project modules
    import * as example from './example';
    import * as helloWorld from './hello-world';

    // CommonJS modules
    const packageJson = require('../package.json');
    ```

### Source code

Whenever the source code is based on classes or not,
they must follow a specific order of declaration.

The order of declaration depends if the source code
is based on [classes](#based-on-classes) or [not](#not-based-on-classes).

#### Based on classes

The order of class members is the following:

1. Public static properties
2. Private static properties
3. Public instance properties
4. Private instance properties
5. Constructor
6. Public static methods
7. Private static methods
8. Getters
9. Setters
10. Public instance methods
11. Private instance methods

**Example:**

```typescript
class Example {
    // 1. Public static properties
    public static readonly PUBLIC_STATIC_PROPERTY: string = 'publicStaticProperty';

    // 2. Private static properties
    private static readonly _PRIVATE_STATIC_PROPERTY: string = 'privateStaticProperty';

    // 3. Public instance properties
    public publicInstanceProperty: string = 'publicInstanceProperty';

    // 4. Private instance properties
    private _privateInstanceProperty: string = 'privateInstanceProperty';

    // 5. Constructor
    constructor() {}

    // 6. Public static methods
    public static publicStaticMethod(): void {}

    // 7. Private static methods
    private static privateStaticMethod(): void {}

    // 8. Getters
    public get privateInstanceProperty(): string {
        return this.privateInstanceProperty;
    }

    // 9. Setters
    public set privateInstanceProperty(value: Readonly<string>) {
        this.privateInstanceProperty = value;
    }

    // 10. Public instance methods
    public publicInstanceMethod(): void {}

    // 11. Private instance methods
    private privateInstanceMethod(): void {}
}
```

#### Not based on classes

- If the code is based on a function,
  then the following statements must be declared in the following order:

    1. Variables that are not constants
    2. Constants
    3. Conditional statements with negation,
       where the flow of the program is interrupted.
       e.g. a conditional statement that throws an error
    4. Any other statement that helps to execute the requested functionality
    5. If it is a function that returns a value,
       the return statement must be the last statement,
       and it must be the value that the function returns
       when the requested functionality is executed correctly

    **Example:**

    ```typescript
    function getUsernameByUserId(userIdToConsult: Readonly<number>): string {
        // 1. Variables that are not constants
        let username = '';

        // 2. Constants
        const validUserId = 1;

        // 3. Conditional statements with negation,
        //    where the flow of the program is interrupted
        if (userIdToConsult !== validUserId)
            throw new Error('The user ID is invalid');

        // 4. Any other statement that helps to execute the requested functionality
        username = 'example';

        // 5. If it is a function that returns a value,
        //    the return statement must be the last statement,
        //    and it must be the value that the function returns
        //    when the requested functionality is executed correctly
        return username;
    }
    ```

- If the code is not based on a function,
  then the following statements must be declared in the following order:

    1. Variables that are not constants
    2. Constants
    3. Conditional statements with negation,
       where the flow of the program is interrupted.
       e.g. a conditional statement that throws an error
    4. Any other statement that helps to execute the requested functionality,
       except functions
    5. Exported functions
    6. Non-exported functions

    **Note:** Both exported and non-exported functions
    must follow the order of declaration for functions.

    **Example:**

    ```typescript
    // 1. Variables that are not constants
    let username: string = null;

    // 2. Constants
    const validUserId = 1;
    const user: User = getUserById(validUserId);

    // 3. Conditional statements with negation,
    //    where the flow of the program is interrupted
    if (user.userId !== validUserId) {
        throw new Error('The user ID is invalid');
    }
  
    // 4. Any other statement that helps to execute the requested functionality,
    //    except functions
    username = user.username;

    // 5. Exported functions
    export function getUsernameByUserId(
        userIdToConsult: Readonly<number>
    ): string {
        return username;
    }

    // 6. Non-exported functions
    function getUserById(userId: Readonly<number>): User {
        return fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((user: User) => user)
            .catch((error: Error) => {
                throw new Error(error.message);
            })
    }
    ```

- Both Import/export statements and source code
  must be ordered alphabetically.

    **Example:**

    ```typescript
    // Good
    import * as cors from 'cors';
    import * as express from 'express';

    import * as example from './example';
    import * as helloWorld from './hello-world';
    import { User } from './user';

    export function getUserById(userId: Readonly<number>): User {
        return fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((user: User) => user)
            .catch((error: Error) => {
                throw new Error(error.message);
            })
    }

    function getUsernameByUserId(userIdToConsult: Readonly<number>): string {
        let username = '';
  
        const validUserId = 1;
        const user: User = getUserById(validUserId);
  
        if (user.userId !== validUserId)
            throw new Error('The user ID is invalid');
  
        username = user.username;
  
        return username;
    }
    ```

    ```typescript
    // Bad
    import * as express from 'express';
    import * as cors from 'cors';

    import * as helloWorld from './hello-world';
    import * as example from './example';

    export function getUserById(userId: Readonly<number>): User {
        return fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((user: User) => user)
            .catch((error: Error) => {
                throw new Error(error.message);
            })
    }

    function getUsernameByUserId(userIdToConsult: Readonly<number>): string {
        let username = '';

        const validUserId = 1;
        const user: User = getUserById(validUserId);

        if (user.userId !== validUserId)
            throw new Error('The user ID is invalid');

        username = user.username;

        return username;
    }
    ```

- Source code must be separated by context using blank lines.

    For example, if there are multiple variable assignments,
    but some of them are assigned to different objects,
    then they must be separated by a blank line.

    **Example:**

    ```typescript
    // Good
    const car: Car = {
        brand: 'example',
        color: 'example',
        model: 'example'
    };
    const user: User = {
        email: 'example@example.com',
        fullName: 'example',
        username: 'example'
    };

    car.brand = 'example2';
    car.color = 'example2';
    car.model = 'example2';

    user.email = 'eg@example.com';
    user.fullName = 'example2';
    user.username = 'example2';
    ```

    ```typescript
    // Bad
    const car: Car = {
        brand: 'example',
        color: 'example',
        model: 'example'
    };
    const user: User = {
        email: 'example@example.com',
        fullName: 'example',
        username: 'example'
    };

    car.brand = 'example2';
    car.color = 'example2';
    car.model = 'example2';
    user.email = 'eg@example.com';
    user.fullName = 'example2';
    user.username = 'example2';
    ```

## Rules for declaring statements

### Rules for import statements

- The import statements must be declared using ECMAScript modules.

    **Example:**

    ```typescript
    // Good
    import * as express from 'express';
    import * as cors from 'cors';
  
    // Bad
    const express = require('express');
    const cors = require('cors');
    ```

- The import statements must be declared at the beginning of the file.

    **Example:**

    ```typescript
    // Good
    import { readFileSync } from 'node:fs';

    const fileContent: string = readFileSync('./file.txt', 'utf-8');
    ```

    ```typescript
    // Bad
    let fileContent = '';
  
    import('node:fs')
        .then(({ readFileSync }: typeof import('node:fs')) => {
            fileContent = readFileSync('./file.txt', 'utf-8');
        })
        .catch((error: Error) => {
            throw new Error(error.message);
        });
    ```

- Never use absolute paths for importing modules.
  Instead, use relative paths.

    **Example:**

    ```typescript
    // Good
    import * as example from './example';
    import * as helloWorld from './hello-world';

    // Bad
    import * as example from 'C:/Users/Example/example';
    import * as helloWorld from 'C:/Users/Example/hello-world';
    ```

- Each group of import statements must be separated by a blank line.

    **Example:**

    ```typescript
    // Good
    // 1. Third-party libraries
    import * as cors from 'cors';
    import * as express from 'express';

    // 2. Project modules
    import * as example from './example';
    import * as helloWorld from './hello-world';
    ```

    ```typescript
    // Bad
    // 1. Third-party libraries
    import * as cors from 'cors';
    import * as express from 'express';
    // 2. Project modules
    import * as example from './example';
    import * as helloWorld from './hello-world';
    ```

### Rules for export statements

- The export statements must be declared
  where the members to be exported are declared.

    **Example:**

    ```typescript
    // Good
    export class Example {
        public example = 'example';
        public helloWorld = 'helloWorld';
        public fullName = 'fullName';
    }

    // Bad
    class Example {
        public example = 'example';
        public helloWorld = 'helloWorld';
        public fullName = 'fullName';
    }

    export { Example };
    ```

    **Exceptions:**

    - If the statement to be exported is a variable
      that changes its value, then the export statement
      must be specified at the end of the file.

        **Example:**

        ```typescript
        // Good
        let example = 'example';
        let helloWorld = 'helloWorld';
        let fullName = 'fullName';
      
        example = 'example2';
        helloWorld = 'helloWorld2';
        fullName = 'fullName2';

        export { example, helloWorld, fullName };
        ```

        ```typescript
        // Bad
        let example = 'example';
        let helloWorld = 'helloWorld';
        let fullName = 'fullName';

        export { example };
        export { helloWorld };
        export { fullName };
        ```

- If there are multiple variables than will be exported
  after changing their values, then they must be exported
  by using a unique export statement.

    **Example:**

    ```typescript
    // Good
    let example = 'example';
    let helloWorld = 'helloWorld';
    let fullName = 'fullName';
  
    example = 'example2';
    helloWorld = 'helloWorld2';
    fullName = 'fullName2';

    export { example, helloWorld, fullName };
    ```

    ```typescript
    // Bad
    let example = 'example';
    let helloWorld = 'helloWorld';
    let fullName = 'fullName';

    example = 'example2';
    helloWorld = 'helloWorld2';
    fullName = 'fullName2';

    export { example };
    export { helloWorld };
    export { fullName };
    ```

- The export statements must be declared
  before members that are not exported.

    **Example:**

    ```typescript
    // Good
    export function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }

    export function greetUser(username: Readonly<string>): void {
        greet(username);
    }
    ```

    **Exceptions:**

    - If the statement is a variable declaration,
      then the export statement must be declared
      after the variables that are not exported.

        **Example:**

        ```typescript
        // Good
        const example = 'example';
        
        export const helloWorld = 'helloWorld';
        ```

        ```typescript
        // Bad
        export const helloWorld = 'helloWorld';

        const example = 'example';
        ```

        Note that the export statements must be separated
        from the variables that are not exported by a blank line.

### Rules for comments

- The comments must be written in English.

    **Example:**

    ```typescript
    // Good
    // This is a comment
    // This is another comment
    ```

    ```typescript
    // Bad
    // Este es un comentario
    // Este es otro comentario
    ```

- Avoid to write comments that describes functionality
  that is already described by the code.

    **Example:**

    ```typescript
    // Good
    function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    // This function greets a user
    function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

- If it is necessary to include a comment for a specific line of code,
  then the comment must be written above the line of code,
  instead of writing it at the end of the line of code.
    
    **Example:**
    
    ```typescript
    // Good
    // The user details are fetched in order to greet the user
    const user: User = fetch('https://example.com/users/1')
        .then((response: Response) => response.json())
        .then((user: User) => user)
        .catch((error: Error) => {
            throw new Error(error.message);
        });
    ```

    ```typescript
    // Bad
    const user: User = fetch('https://example.com/users/1')
        .then((response: Response) => response.json())
        .then((user: User) => user)
        .catch((error: Error) => {
            throw new Error(error.message);
        }); // The user details are fetched in order to greet the user
    ```

- Don't write JSDoc comments for the following statements:

    - Import statements
    - Export statements
    - Variable declarations
    - Constant declarations
    - Parameter declarations
    - Class declarations
    - Interface declarations
    - Type declarations
    - Enum declarations
    - Decorator declarations
    - Module alias declarations

    Instead, write comments for the following JSDoc statements:

    - `@throws`

    **Example:**
    
    ```typescript
    // Good
    /**
     * @throws {Error} The user ID is invalid
     */
    function greetUser(userId: Readonly<number>): void {
        if (userId !== 1) {
            throw new Error('The user ID is invalid');
        }
    }
    ```
    
    ```typescript
    // Bad
    /**
     * @param {number} userId The user ID
     * @throws {Error} The user ID is invalid
     */
    function greetUser(userId: Readonly<number>): void {
        if (userId !== 1) {
            throw new Error('The user ID is invalid');
        }
    }
    ```

### Rules for declaring variables

- Never declare variables using the `var` keyword.

    **Example:**

    ```typescript
    // Good
    const example = 'example';
    const helloWorld = 'helloWorld';
    const fullName = 'fullName';
    ```

    ```typescript
    // Bad
    var example = 'example';
    var helloWorld = 'helloWorld';
    var fullName = 'fullName';
    ```

- The variables must be declared
  using the `const` keyword whenever it is possible.

    **Example:**

    ```typescript
    // Good
    const example = 'example';
    const helloWorld = 'helloWorld';
    const fullName = 'fullName';
    ```

    ```typescript
    // Bad
    let example = 'example';
    let helloWorld = 'helloWorld';
    let fullName = 'fullName';
    ```

- Never declare primitive type variables
  using the wrapper classes.

    **Example:**

    ```typescript
    // Good
    const username = 'example';
    const minimumUserAge = 13;
    const shouldInitializeCharacterCreation = true;
    ```

    ```typescript
    // Bad
    const username = String('example');
    const minimumUserAge = new Number(13);
    const shouldInitializeCharacterCreation = new Boolean(true);
    ```

- When the variable value is not modified in any way
  e.g. replacing characters, adding characters, etc.
  then the variable must be declared
  using the `Readonly<T>` utility type.

    **Example:**

    ```typescript
    // Good
    const example: Readonly<string> = 'example';
    const helloWorld: Readonly<string> = 'helloWorld';
    const fullName: Readonly<string> = 'fullName';
    ```

    ```typescript
    // Bad
    const example = 'example';
    const helloWorld = 'helloWorld';
    const fullName = 'fullName';
    ```

### Rules for declaring arrays

- The array typing must be declared
  using the syntax `T[]` instead of `Array<T>`.

    **Example:**

    ```typescript
    // Good
    const example: string[] = ['example'];
    const helloWorld: string[] = ['helloWorld'];
    const fullName: string[] = ['fullName'];
    ```

    ```typescript
    // Bad
    const example: Array<string> = ['example'];
    const helloWorld: Array<string> = ['helloWorld'];
    const fullName: Array<string> = ['fullName'];
    ```

- Never declare arrays using the `Array` constructor.

    **Example:**

    ```typescript
    // Good
    const example: string[] = ['example'];
    const helloWorld: string[] = ['helloWorld'];
    const fullName: string[] = ['fullName'];
    ```

    ```typescript
    // Bad
    const example: string[] = new Array('example');
    const helloWorld: string[] = new Array('helloWorld');
    const fullName: string[] = new Array('fullName');
    ```

    **Exceptions:**

    - When the array must be defined with a specific length,
      then it must be declared using the `Array` constructor.

        **Example:**

        ```typescript
        // Good
        const example: string[] = new Array(1);
        const helloWorld: string[] = new Array(1);
        const fullName: string[] = new Array(1);
      
        example[0] = 'example';
        helloWorld[0] = 'helloWorld';
        fullName[0] = 'fullName';
        ```

        ```typescript
        // Bad
        const example: string[] = ['example'];
        const helloWorld: string[] = ['helloWorld'];
        const fullName: string[] = ['fullName'];
        ```

    Note that it is still possible to declare arrays
    using the `from()` method from the `Array` class
    for declaring arrays from an iterable object.

- When the array items are not modified,
  or the array size is not modified
  then the array must be declared
  using the `ReadonlyArray<T>` utility type.

    **Example:**

    ```typescript
    // Good
    const example: ReadonlyArray<string> = ['example'];
    const helloWorld: ReadonlyArray<string> = ['helloWorld'];
    const fullName: ReadonlyArray<string> = ['fullName'];
    ```

    ```typescript
    // Bad
    const example: string[] = ['example'];
    const helloWorld: string[] = ['helloWorld'];
    const fullName: string[] = ['fullName'];
    ```

### Rules for declaring classes

- Avoid to extend classes. Extending classes
  can complexify the code, and can cause
  unexpected behaviors. Instead, use composition.

    **Example:**

    ```typescript
    // Good
    class Example {
        public example = 'example';
        public helloWorld = 'helloWorld';
        public fullName = 'fullName';
    }
    ```

    ```typescript
    // Bad
    class Example extends ParentClass {
        public example = 'example';
        public helloWorld = 'helloWorld';
        public fullName = 'fullName';
    }
    ```

### Rules for class's members

- All the class members must be declared
  using an access modifier.

    **Example:**

    ```typescript
    // Good
    class Example {
        public example = 'example';

        private _helloWorld = 'helloWorld';
    }

    // Bad
    class Example {
        example: string = 'example';

        _helloWorld: string = 'helloWorld';
    }
    ```

- The instance properties must be declared as arguments of the constructor,
  never outside of it.

    **Example:**

    ```typescript
    // Good
    class User {
        constructor(
            public readonly username: Readonly<string>,
            public readonly age: Readonly<number>
        ) {}
    }

    // Bad
    class User {
        public readonly username: Readonly<string>;
        public readonly age: Readonly<number>;

        constructor(
            username: Readonly<string>,
            age: Readonly<number>
        ) {
            this.username = username;
            this.age = age;
        }
    }
    ```

- If the value of a property is a constant,
  then it must be declared as a static property,
  and must be declared as `readonly`.

    **Example:**

    ```typescript
    // Good
    class Example {
        public static readonly EXAMPLE: string = 'example';
        public static readonly HELLO_WORLD: string = 'helloWorld';
    }
    ```

    ```typescript
    // Bad
    class Example {
        public EXAMPLE: string = 'example';
        public HELLO_WORLD: string = 'helloWorld';
    }
    ```

- If a method is overwriting a method from a parent class,
  then it must be declared using the `override` keyword.

    **Example:**

    ```typescript
    // Good
    class Example extends ParentClass {
        public override example(): void {}
    }
    ```

    ```typescript
    // Bad
    class Example extends ParentClass {
        public example(): void {}
    }
    ```

### Rules for declaring functions

- Functions must always be declared
  using the `function` keyword.

    **Example:**

    ```typescript
    // Good
    function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    const greetUser = (username: Readonly<string>): void => {
        greet(username);
    };

    const greet = (stranger: Readonly<string>): void => {
        console.log(`Hello, ${stranger}!`);
    };
    ```

    **Exceptions:**

    - If the function is a callback function,
      then it must be declared using the arrow function syntax.

        **Example:**

        ```typescript
        // Good
        const example = [1, 2, 3].map((number: Readonly<number>): number => number * 2);
        ```

        ```typescript
        // Bad
        const example = [1, 2, 3].map(function (number: Readonly<number>): number {
            return number * 2;
        });
        ```

### Rules for function/method's parameters

- Avoid to reassign the value of a parameter
  inside the function whenever it is possible.

    **Example:**

    ```typescript
    // Good
    function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    function greetUser(username: string): void {
        username = username.trim();
        greet(username);
    }

    function greet(stranger: string): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

- When the parameter value is not reassigned,
  the parameters must be declared
  using the `Readonly<T>` utility type.

    **Example:**

    ```typescript
    // Good
    function greetUser(username: Readonly<string>): void {
        greet(username);
    }

    function greet(stranger: Readonly<string>): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    function greetUser(username: string): void {
        greet(username);
    }

    function greet(stranger: string): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

- Avoid to declare more than 3 parameters.

    **Example:**

    ```typescript
    // Good
    function greetUser(
        username: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>
    ): void {
        greet(username, fullName, age);
    }

    function greet(
        stranger: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>
    ): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    function greetUser(
        username: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>,
        country: Readonly<string>
    ): void {
        greet(username, fullName, age, country);
    }

    function greet(
        stranger: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>,
        country: Readonly<string>
    ): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

- If the function has more than 3 parameters,
  then the parameters must be declared
  using an object destructuring.
    
    **Example:**
    
    ```typescript
    // Good
    function greetUser({
        username,
        fullName,
        age,
        country
    }: {
        username: Readonly<string>;
        fullName: Readonly<string>;
        age: Readonly<number>;
        country: Readonly<string>;
    }): void {
        greet(username, fullName, age, country);
    }

    function greet({
        stranger,
        fullName,
        age,
        country
    }: {
        stranger: Readonly<string>;
        fullName: Readonly<string>;
        age: Readonly<number>;
        country: Readonly<string>;
    }): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

    ```typescript
    // Bad
    function greetUser(
        username: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>,
        country: Readonly<string>
    ): void {
        greet(username, fullName, age, country);
    }

    function greet(
        stranger: Readonly<string>,
        fullName: Readonly<string>,
        age: Readonly<number>,
        country: Readonly<string>
    ): void {
        console.log(`Hello, ${stranger}!`);
    }
    ```

### Rules for variable assignments

- Variable assignments must be ordered by name of variables
  whenever it is possible.

    **Example:**

    ```typescript
    // Good
    const user: User = new User();

    user.email = 'example@example.com';
    user.fullName = 'example';
    user.username = 'example';
    ```

    ```typescript
    // Bad
    const user: User = new User();

    user.username = 'example';
    user.fullName = 'example';
    user.email = 'example@example.com';
    ```

- Variable assignments must be separated by context using blank lines.

    **Example:**

    ```typescript
    // Good
    const car: Car = {
        brand: 'example',
        color: 'example',
        model: 'example'
    };
    const user: User = {
        email: 'example@example.com',
        fullName: 'example',
        username: 'example'
    };

    car.brand = 'example2';
    car.color = 'example2';
    car.model = 'example2';

    user.email = 'eg@example.com';
    user.fullName = 'example2';
    user.username = 'example2';
    ```

    ```typescript
    // Bad
    const car: Car = {
        brand: 'example',
        color: 'example',
        model: 'example'
    };
    const user: User = {
        email: 'example@example.com',
        fullName: 'example',
        username: 'example'
    };

    car.brand = 'example2';
    car.color = 'example2';
    car.model = 'example2';
    user.email = 'eg@example.com';
    user.fullName = 'example2';
    user.username = 'example2';
    ```

### Rules for conditional statements

- If the conditional statements is checking equality,
  then the comparison must be done using
  triple equals (`===`) and not equals (`!==`) operators.

    **Example:**

    ```typescript
    // Good
    const username = 'example';

    if (username === 'example') {
        console.log('Hello, world!');
    }
    ```

    ```typescript
    // Bad
    const username = 'example';

    if (username == 'example') {
        console.log('Hello, world!');
    }
    ```

- If the conditional statement is a simple conditional statement,
  then it must be declared using the ternary operator.

    **Example:**

    ```typescript
    // Good
    const username = 'example';
    const helloWorld = username === 'example' ? 'helloWorld' : 'helloWorld2';
    ```

    ```typescript
    // Bad
    const username = 'example';
    let helloWorld = '';

    if (username === 'example') {
        helloWorld = 'helloWorld';
    } else {
        helloWorld = 'helloWorld2';
    }
    ```

- If the conditional statement is a simple conditional statement,
  but it has only one statement inside the conditional block,
  then the conditional statement must be declared
  without using curly braces.

    **Example:**

    ```typescript
    // Good
    if (true) console.log('Hello, world!');
    ```

    ```typescript
    // Bad
    if (true) {
        console.log('Hello, world!');
    }
    ```

- Never use else statements with conditional statements.
  If the conditional is evaluating more than one complex condition,
  which at the same time are similar to each other,
  then they can be evaluated using `else-if` statements instead.

    **Example:**

    ```typescript
    // Good
    let user: User = null;

    const userId = 1;

    if (userId === 1)
        console.log('Hello, world!');
    else if (userId > 1) {
        fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((usr: User) => user = usr)
            .catch((error: Error) => {
                throw new Error(error.message);
            });
    }
    ```

    ```typescript
    // Bad
    if (true) {
        console.log('Hello, world!');
    } else {
        console.log('Hello, world!');
    }
    ```

- If the conditional is evaluating a single variable,
  then the conditional statement must be declared
  using the `switch` statement.

    **Example:**

    ```typescript
    // Good
    const username = 'example';

    switch (username) {
        case 'example':
            console.log('Hello, world 1!');
            break;
        case 'example2':
            console.log('Hello, world 2!');
            break;
        default:
            console.log('Hello, world!');
            break;
    }
    ```

    ```typescript
    // Bad
    const username = 'example';

    if (username === 'example') {
        console.log('Hello, world 1!');
    } else if (username === 'example2') {
        console.log('Hello, world 2!');
    } else {
        console.log('Hello, world!');
    }
    ```

### Rules for switch statements

- All switch statements must have a `default` case.

    **Example:**

    ```typescript
    // Good
    const username = 'example';

    switch (username) {
        case 'example':
            console.log('Hello, world 1!');
            break;
        case 'example2':
            console.log('Hello, world 2!');
            break;
        default:
            console.log('Hello, world!');
            break;
    }
    ```

    ```typescript
    // Bad
    const username = 'example';

    switch (username) {
        case 'example':
            console.log('Hello, world 1!');
            break;
        case 'example2':
            console.log('Hello, world 2!');
            break;
    }
    ```

### Rules for `for` loops

- If the `for` loop is iterating over an array,
  and it is not necessary to know the index of the array,
  then it must be declared using the `for-of` statement.

    **Example:**

    ```typescript
    // Good
    const example = ['example', 'example2', 'example3'];

    for (const item of example) {
        console.log(item);
    }
    ```

    ```typescript
    // Bad
    const example = ['example', 'example2', 'example3'];

    for (let i = 0; i < example.length; i++) {
        console.log(example[i]);
    }
    ```

- If the `for` loop is iterating over an object,
  then it must be declared using the `for-in` statement.
    
    **Example:**
    
    ```typescript
    // Good
    const example = {
        example: 'example',
        example2: 'example2',
        example3: 'example3'
    };

    for (const item in example) {
        console.log(example[item]);
    }
    ```

     ```typescript
     // Bad
     const example = {
         example: 'example',
         example2: 'example2',
         example3: 'example3'
     };

     for (let i = 0; i < Object.keys(example).length; i++) {
         console.log(example[Object.keys(example)[i]]);
     }
     ```

- If the `for` loop's body has only one statement,
  then the `for` loop must be declared
  without using curly braces.

    **Example:**

    ```typescript
    // Good
    const example = ['example', 'example2', 'example3'];

    for (const item of example)
        console.log(item);
    ```

    ```typescript
    // Bad
    const example = ['example', 'example2', 'example3'];

    for (const item of example) {
        console.log(item);
    }
    ```

### Rules for throwing errors

- Errors always must be thrown using the `Error` class.

    **Example:**

    ```typescript
    // Good
    throw new Error('The user ID is invalid');
    ```

    ```typescript
    // Bad
    throw 'The user ID is invalid';
    ```

### Rules for returning values

- Avoid to return `undefined` values.
  Instead, return `null` values, or throw an exception.

    **Example:**

    ```typescript
    // Good
    function getUsernameByUserId(userIdToConsult: Readonly<number>): string {
        let username = '';

        const validUserId = 1;
        const user: User = getUserById(validUserId);

        if (user.userId !== validUserId)
            throw new Error('The user ID is invalid');

        username = user.username;

        return username;
    }
    ```

    ```typescript
    // Bad
    function getUsernameByUserId(userIdToConsult: Readonly<number>): string {
        let username = '';

        const validUserId = 1;
        const user: User = getUserById(validUserId);

        if (user.userId !== validUserId)
            return undefined;

        username = user.username;

        return username;
    }
    ```

### Rules for blocks

- If the block has less than four statements inside
  (without conditionals or loops),
  the statements are not of the same type,
  and there is only one member of each type,
  e.g: they are not variable declarations,
  then they don't need to be separated by a blank line.

    **Example:**
    
    ```typescript
    // Good
    export async function greetUser(userId: Readonly<number>): void {
        const user: User = await getUserById(userId);
        console.log(`Hello, user ${user.userId}!`);
    }

    async function getUserById(userId: Readonly<number>): User {
        return fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((user: User) => user)
            .catch((error: Error) => {
                throw new Error(error.message);
            })
    }
    ```

    ```typescript
    // Bad
    export async function greetUser(userId: Readonly<number>): void {
        let username = '';
        const user: User = await getUserById(validUserId);
        username = user.username;
        console.log(`Hello, ${username}!`);
    }

    async function getUserById(userId: Readonly<number>): User {
        return fetch(`https://example.com/users/${userId}`)
            .then((response: Response) => response.json())
            .then((user: User) => user)
            .catch((error: Error) => {
                throw new Error(error.message);
            })
    }
    ```

    The following statements are considered as different type:

    - Variable declarations (including constants)
    - Variable assignments
    - Console logs
    - Function calls
    - Function returns

## Type system

### Rules for specifying types

- Types must always be specified,
  except for variables that are declared with a primitive value
  (`string`, `number`, `boolean`).

    **Example:**

    ```typescript
    // Good
    const example = 'example';
    const helloWorld = 'helloWorld';
    const fullName = 'fullName';
    ```

    ```typescript
    // Bad
    const example: string = 'example';
    const helloWorld: string = 'helloWorld';
    const fullName: string = 'fullName';
    ```

- Never use the `any` type.
  Instead, use the `unknown` type.

    **Example:**

    ```typescript
    // Good
    const example: unknown = 'example';
    const helloWorld: unknown = 'helloWorld';
    const fullName: unknown = 'fullName';
    ```

    ```typescript
    // Bad
    const example: any = 'example';
    const helloWorld: any = 'helloWorld';
    const fullName: any = 'fullName';
    ```

- The type must be specified
  using the `T | null` union type
  whenever the value can be `null`.

    **Example:**

    ```typescript
    // Good
    const example: string | null = null;
    const helloWorld: string | null = null;
    const fullName: string | null = null;
    ```

    ```typescript
    // Bad
    const example: string = null;
    const helloWorld: string = null;
    const fullName: string = null;
    ```

- The type must be specified,
  using the `T | undefined` union type
  whenever the value can be `undefined`.
    
    **Example:**
    
    ```typescript
    // Good
    const example: string | undefined = undefined;
    const helloWorld: string | undefined = undefined;
    const fullName: string | undefined = undefined;
    ```

    ```typescript
    // Bad
    const example: string = undefined;
    const helloWorld: string = undefined;
    const fullName: string = undefined;
    ```

### Rules for type assertions

- The type assertions must be declared
  using the `as` keyword.

    **Example:**

    ```typescript
    // Good
    const example = 'example' as string;
    const helloWorld = 'helloWorld' as string;
    const fullName = 'fullName' as string;
    ```

    ```typescript
    // Bad
    const example = <string>'example';
    const helloWorld = <string>'helloWorld';
    const fullName = <string>'fullName';
    ```

    **Exceptions:**

    - Type assertions for generics must be declared
      using the `<T>` syntax.

        **Example:**

        ```typescript
        // Good
        function greetUser(username: Readonly<string>): void {
            greet<string>(username);
        }
      
        function greet<T>(stranger: Readonly<T>): void {
            console.log(`Hello, ${stranger}!`);
        }
        ```

        ```typescript
        // Bad
        function greetUser(username: Readonly<string>): void {
            greet(username as string);
        }
      
        function greet<T>(stranger: Readonly<T>): void {
            console.log(`Hello, ${stranger}!`);
        }
        ```

    - For specifying the type of object literal,
      type annotations (`: T`) must be used instead of type assertions.

        **Example:**

        ```typescript
        // Good
        const example: { example: string } = { example: 'example' };
        const helloWorld: { helloWorld: string } = { helloWorld: 'helloWorld' };
        const fullName: { fullName: string } = { fullName: 'fullName' };
        ```

        ```typescript
        // Bad
        const example = { example: 'example' } as { example: string };
        const helloWorld = { helloWorld: 'helloWorld' } as { helloWorld: string };
        const fullName = { fullName: 'fullName' } as { fullName: string };
        ```

### Interfaces vs. type aliases

- For declaring the members of an object,
  use interfaces instead of type aliases.

    **Example:**

    ```typescript
    // Good
    interface Example {
        example: string;
        helloWorld: string;
        fullName: string;
    }
    ```

    ```typescript
    // Bad
    type Example = {
        example: string;
        helloWorld: string;
        fullName: string;
    };
    ```

    Note that classes could be used for this purpose, too.

- For declaring the members of a function,
  use type aliases instead of interfaces.
    
    **Example:**
    
    ```typescript
    // Good
    type Example = (username: Readonly<string>) => void;
    ```

    ```typescript
    // Bad
    interface Example {
        (username: Readonly<string>): void;
    }
    ```

- For declaring type unions,
  use type aliases instead of interfaces.

    **Example:**

    ```typescript
    // Good
    type Example = string | number | boolean;
    ```

    ```typescript
    // Bad
    interface Example {
        example?: string;
        helloWorld?: number;
        fullName?: boolean;
    }
    ```

### Rules for declaring types for objects with unknown properties

- If the object has unknown properties,
  then the type must be declared using the `Record<K, T>` utility type.

    **Example:**

    ```typescript
    // Good
    const example: Record<string, string> = {
        example: 'example',
        helloWorld: 'helloWorld',
        fullName: 'fullName'
    };
    ```

    ```typescript
    // Bad
    const example: { [key: string]: string } = {
        example: 'example',
        helloWorld: 'helloWorld',
        fullName: 'fullName'
    };
    ```
