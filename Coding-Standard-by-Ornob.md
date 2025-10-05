# Coding Conventions and Guidelines (StandardJS Style Guide)

**Date:** 06 October 2025  
**Prepared By:** Shihaful Islam Ornob(SIO) 

## **Naming Convention**

### General

- Avoid overly generic or lengthy names. For example:

Bad Practice: _data_structure, my_list, info_map, dictionary_for_the_purpose_of_storing_data_representing_word_definitions_

Good Practice: _user_profile, menu_options, word_definitions_

- Use **camelCase** for variable and function names.
- Use **PascalCase** for class and component names.
- Abbreviations should be consistent (e.g., httpServer, not HTTPServer).

### Files & Folders

- - Use **_kebab-case_** for files and folders.
    - **Example:** user-profile.js, auth-service.js
    - Next.js pages must follow its routing conventions (file name = route).

### Variables

- - Always use **_const_** for values that don't change, **_let_** if reassigned.
    - **Example:** 
         ```javascript
          const count = 10
          let name = 'Ornob '
        ```
    - Never use **_var_**.

### Functions

- - Function names should be **_camelCase_**.

### Constants

- - Use UPPER_SNAKE_CASE for constants.
    - **Example:**
```javscript
const API_URL = "<https://example.com>"
```
### Boolean Names

- - Prefix with is, has, can or should.
    - **Example:** _isLoggedIn, hasAccess_. _canEdit_

### React Components & Classes

- - Use **PascalCase** for React components and ES6 classes.
    - **Example:**
```javscript
class UserProfile extends Component{}

function AuthContext() {}
```
**Code Layout**

## Indentation

- - Indentation means the number of spaces (or tabs) you put at the start of the line.
    - Use 2 spaces per indentation level
    - Spaces are preferred over tabs.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **function getUser(){**<br><br>**console.log('user')**<br><br>**}** | **function getUser () {**<br><br>**console.log('user')**<br><br>**}** |

## Maximum Line Length and Line break

- - Limit all lines to a maximum of 80-100 characters.
    - Break long lines sensibly and keep indentation consistent.

## Semicolons

- - **Do not use semicolons** - StandardJS automatically handles them.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **const user='Ornob'** | **const user='Ornob';** |

## Quotes

- - Use single quotes (' ') for strings.
    - In JSX, double quotes (" ") are allowed.
    - **Example:**

**const msg = 'Hello'**

**&lt;Button type="submit"&gt;Click&lt;/Button&gt;**

|     |     |
| --- | --- |

## Trailing Commas

- - Always include _trailing commas_ in objects and arrays to make diffs cleaner.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **const user = {**<br><br>**id: 1,**<br><br>**name: 'Ornob'**<br><br>**}** | **const user = {**<br><br>**id: 1,**<br><br>**name: 'Ornob',**<br><br>**}** |

**Others for MERN+Next.js**

## Functions

- - Prefer **arrow functions** for anonymous or inline functions.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **function add (a,b) {**<br><br>**return a+b;**<br><br>**}** | **const add = (a, b) => a + b** |

## Props

- - Always destructure props in React components for clarity.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **function User(props) {**<br><br>**return &lt;p&gt;{name}&lt;/p&gt;**<br><br>**}** | **function User({ name, age }) {**<br><br>**return &lt;p&gt;{name}&lt;/p&gt;**<br><br>**}** |

## Async/Await + try/catch

- - Use async/await instead of .then() and .catch().
    - Always handle errors properly using try/catch.
    - Keep error messages clear and informative.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **app.get('/user', async (req, res) => {**<br><br>**const user = await User.findById(req.params.id)**<br><br>**res.send(user)**<br><br>**)** | **app.get('/user', async (req, res) => {**<br><br>**try {**<br><br>**const user = await User.findById(req.params.id)**<br><br>**res.send(user)**<br><br>**} catch (err) {**<br><br>**res.status(500).send({ error: err.message })**<br><br>**}**<br><br>**})** |

## Mongoose

- - Model names should be _PascalCase_.
    - Collection names should be lowercase plural.

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **const User = mongoose.model('User', userSchema,')** | const User = mongoose.model('User', userSchema, 'users') |

- - **Example:**

## Documentation and Comments

- - Use **JSDoc** for functions and important modules.
```javscript

/\*\*

\* Fetch user by ID

\* @param {string} id

\* @returns {Promise&lt;User&gt;}

\*/

const getUser = async (id) => {

return User.findById(id)

}
```

- - In comments explain **WHY** not **WHAT**.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **// increment 1**<br><br>**I++** | // retrying failed request with exponential backoff<br><br>i++ |

## Imports & Exports

- - Use ES Modules (import/export) syntax.
    - Do not use _require()_ or _module.exports_.
    - **Example:**

| **❌ Bad** | **✅ Good** |
| --- | --- |
| **const express=require('express')**<br><br>**export default app** | import express from 'express'<br><br>export default app |


## Important Tool:

**StandardJS** is an opinionated JavaScript style guide, linter, and formatter in one.  
It **automatically enforces clean, consistent code style** and eliminates the need for configuration files.

**Why StandardJS?**

- No semicolons (they're automatically handled).
- No configuration - just one rule set.
- Enforces consistent spacing, naming, and indentation.
- Prevents most common mistakes automatically.

**Steps to Set Up StandardJS**

- **Install VS Code**
- **Install the StandardJS Extension** from VS Code Marketplace.
- **Install StandardJS in your project:**

npm install standard --save-dev

- **Run StandardJS to check your code:**

npx standard

- **Fix issues automatically:**

npx standard -fix

**Example**

To automatically format code on save:
```bash
{

"editor.formatOnSave": true,

"standard.enable": true

}
```

**Summary**

Using **StandardJS** ensures that:

- Your codebase remains **clean, readable, and consistent**.
- All developers follow the same **minimalist, semicolon-free** convention.
- You save time on formatting and focus more on logic and structure.

# References

- <https://standardjs.com>
- <https://react.dev/learn>
- <https://nextjs.org/docs>
- <https://nodejs.org/en/docs>