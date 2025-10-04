'''Date:''' 04 October 2025
'''Prepared By:''' Sakib Hasan (SH)  

---

== Coding Standard: MERN + Next.js (Airbnb Style) ==

=== Naming Conventions ===
* '''General:''' Use descriptive, meaningful names.  
** ❌ Bad: <code>data_structure</code>, <code>my_list</code>  
** ✅ Good: <code>userProfile</code>, <code>menuOptions</code>  

* '''Files & Folders:''' Use kebab-case.  
** Example: <code>user-profile.js</code>, <code>auth-service.js</code>  

* '''Variables & Functions:''' Use camelCase.  
** Example: <code>userId</code>, <code>fetchData()</code>  

* '''React Components & Classes:''' Use PascalCase.  
** Example: <code>UserProfile</code>, <code>AuthContext</code>  

* '''Constants:''' Use UPPER_SNAKE_CASE.  
** Example: <code>API_BASE_URL</code>, <code>MAX_RETRY_COUNT</code>  

* '''Booleans:''' Prefix with is/has/can/should.  
** Example: <code>isLoggedIn</code>, <code>hasAccess</code>  

---

=== Code Layout ===

==== Indentation ====
* Use 2 spaces (Airbnb standard).
<syntaxhighlight lang="javascript">
function add(a, b) {
  if (a > b) {
    return a + b;
  }
  return b;
}
</syntaxhighlight>

==== Maximum Line Length & Line Breaks ====
* Limit lines to 100 characters.
* Indent continued lines properly.

==== Semicolons ====
* Always required.  
<syntaxhighlight lang="javascript">
const name = 'Sakib';
</syntaxhighlight>

==== Quotes ====
* JavaScript: single quotes  
* JSX: double quotes
<syntaxhighlight lang="javascript">
const msg = 'Hello';
<Button type="submit">Click</Button>
</syntaxhighlight>

==== Trailing Commas ====
* Use trailing commas in multi-line objects/arrays.
<syntaxhighlight lang="javascript">
const user = {
  id: 1,
  name: 'Alice',
};
</syntaxhighlight>

---

=== React / Next.js Conventions ===

==== Functions / Arrow Functions ====
* Prefer arrow functions.
<syntaxhighlight lang="javascript">
const add = (a, b) => a + b;
</syntaxhighlight>

==== Props ====
* Always destructure props.
<syntaxhighlight lang="javascript">
function User({ name, age }) {
  return <p>{name}</p>;
}
</syntaxhighlight>

=== Backend (Node.js + Express) ===
* Always use async/await with try/catch.
<syntaxhighlight lang="javascript">
app.get('/user', async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    res.send(user);
  } catch (err) {
    res.status(500).send({ error: err.message });
  }
});
</syntaxhighlight>

---

=== Mongoose / MongoDB ===
* Models: PascalCase  
* Collections: lowercase plural
<syntaxhighlight lang="javascript">
const User = mongoose.model('User', userSchema, 'users');
</syntaxhighlight>

---

=== Documentation & Comments ===
* Use JSDoc for functions.
<syntaxhighlight lang="javascript">
/**
 * Fetch user by ID
 * @param {string} id
 * @returns {Promise<User>}
 */
const getUser = async (id) => {
  return User.findById(id);
};
</syntaxhighlight>

* Explain WHY, not WHAT.
<syntaxhighlight lang="javascript">
// retrying failed request with exponential backoff
i++;
</syntaxhighlight>

---

=== Imports & Exports ===
* Use ES6 modules, not require.
<syntaxhighlight lang="javascript">
import express from 'express';
export default app;
</syntaxhighlight>


---
=== Important Tool: Airbnb Style Guide ===

The '''Airbnb Style Guide''' is a set of rules built on ESLint.  
ESLint checks your code for errors, bad practices, and style violations.  
It is '''rule-based''', not just formatting. It’s like a grammar checker for code.  

When you install ESLint + Airbnb config, it means ESLint will enforce the Airbnb JavaScript Style Guide in your project.

=== Steps to Set Up ESLint with Airbnb Style Guide ===
# Install VS Code.
# Install the ESLint Extension in VS Code.
# Install the Airbnb config:
<syntaxhighlight lang="bash">
npm install --save-dev eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react eslint-plugin-react-hooks
</syntaxhighlight>
# Extend Airbnb in <code>.eslintrc.json</code>:
<syntaxhighlight lang="json">
{
  "extends": ["airbnb", "airbnb/hooks"]
}
</syntaxhighlight>
# Now ESLint checks your code against Airbnb rules.

---

=== References ===
* [https://github.com/airbnb/javascript Airbnb JavaScript Style Guide]  
* [https://nextjs.org/docs Next.js Documentation]  
* [https://react.dev/learn React Documentation]  
* [https://typescript-eslint.io/ TypeScript ESLint]  

