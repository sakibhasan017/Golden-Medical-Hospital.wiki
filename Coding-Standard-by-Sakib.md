# Coding Standard: MERN + Next.js (Airbnb Style)

**Date:** 04 October 2025  
**Prepared By:** MD. Sakib Hasan (SH)  

---

## Naming Conventions

- **General:** Use descriptive, meaningful names.  
  ❌ Bad: `data_structure`, `my_list`  
  ✅ Good: `userProfile`, `menuOptions`  

- **Files & Folders:** Use kebab-case.  
  Example: `user-profile.js`, `auth-service.js`  

- **Variables & Functions:** Use camelCase.  
  Example: `userId`, `fetchData()`  

- **React Components & Classes:** Use PascalCase.  
  Example: `UserProfile`, `AuthContext`  

- **Constants:** Use UPPER_SNAKE_CASE.  
  Example: `API_BASE_URL`, `MAX_RETRY_COUNT`  

- **Booleans:** Prefix with is/has/can/should.  
  Example: `isLoggedIn`, `hasAccess`  

---

## Code Layout

### Indentation
- Use 2 spaces (Airbnb standard).  
```javascript
function add(a, b) {
  if (a > b) {
    return a + b;
  }
  return b;
}
```

### Maximum Line Length & Line Breaks
- Limit lines to 100 characters.  
- Indent continued lines properly.  

### Semicolons
- Always required.  
```javascript
const name = 'Sakib';
```

### Quotes
- JavaScript: single quotes  
- JSX: double quotes  
```javascript
const msg = 'Hello';
<Button type="submit">Click</Button>
```

### Trailing Commas
- Use trailing commas in multi-line objects/arrays.  
```javascript
const user = {
  id: 1,
  name: 'Alice',
};
```

## React / Next.js Conventions

### Functions / Arrow Functions
- Prefer arrow functions.  
```javascript
const add = (a, b) => a + b;
```

### Props
- Always destructure props.  
```javascript
function User({ name, age }) {
  return <p>{name}</p>;
}
```

## Backend (Node.js + Express)
- Always use async/await with try/catch.  
```javascript
app.get('/user', async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    res.send(user);
  } catch (err) {
    res.status(500).send({ error: err.message });
  }
});
```

## Mongoose / MongoDB
- Models: PascalCase  
- Collections: lowercase plural  
```javascript
const User = mongoose.model('User', userSchema, 'users');
```

## Documentation & Comments

- Use JSDoc for functions.  
```javascript
/**
 * Fetch user by ID
 * @param {string} id
 * @returns {Promise<User>}
 */
const getUser = async (id) => {
  return User.findById(id);
};
```

-Explain WHY, not WHAT.
```javascript
// retrying failed request with exponential backoff
i++;
```

## Imports & Exports
- Use ES6 modules, not require.  
```javascript
import express from 'express';
export default app;
```

## Important Tool: Airbnb Style Guide

The **Airbnb Style Guide** is a set of rules built on ESLint.  
ESLint checks your code for errors, bad practices, and style violations.  
It is **rule-based**, not just formatting. It’s like a grammar checker for code.

When you install ESLint + Airbnb config, it means ESLint will enforce the Airbnb JavaScript Style Guide in your project.

### Steps to Set Up ESLint with Airbnb Style Guide
1. Install VS Code.  
2. Install the ESLint Extension in VS Code.  
3. Install the Airbnb config:  
```bash
npm install --save-dev eslint eslint-config-airbnb eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react eslint-plugin-react-hooks
```
4. Extend Airbnb in .eslintrc.json:
```javascript
{
  "extends": ["airbnb", "airbnb/hooks"]
}
```

5. Now ESLint checks your code against Airbnb rules.


## References

- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)  
- [Next.js Documentation](https://nextjs.org/docs)  
- [React Documentation](https://react.dev/learn)  
- [TypeScript ESLint](https://typescript-eslint.io/)



