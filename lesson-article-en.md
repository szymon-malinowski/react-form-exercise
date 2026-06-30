###### Topics

Form Basics in React

- Difference between Controlled and Uncontrolled Inputs
- State handling for form data with `useState`
- Processing and submitting form values

Form Validation

- Manual validation of inputs with React
- Implementing validation rules and error messages
- Handling invalid form states effectively

<br><br><br>
# 🧾 Form Basics in React

Forms are among the most important everyday tasks in React. You need them for login pages, search fields, registrations, filters, settings, or checkout processes. Especially in React 19, the classic fundamentals remain: You decide whether React controls the input value or whether the DOM manages the value itself. This is the central difference between **controlled** and **uncontrolled** inputs. The official React documentation explicitly explains that you can use inputs either controlled or uncontrolled, and that an input should not switch between these modes during its lifetime ([`<input>`](https://react.dev/reference/react-dom/components/input)).

<br><br><br>
## 🔁 Difference Between Controlled and Uncontrolled Inputs

A form field in React is basically regular HTML—like an `<input>`, `<textarea>`, or `<select>`. The crucial point is: **Where does the “truth” about the current value reside?** If it’s in React state, the field is controlled. If it’s directly in the DOM, the field is uncontrolled ([`<input>`](https://react.dev/reference/react-dom/components/input), [`<select>`](https://react.dev/reference/react-dom/components/select), [`<textarea>`](https://react.dev/reference/react-dom/components/textarea)).

### Controlled Inputs

With a **controlled input**, React stores the current value in state. The input field always shows exactly what is in the state. When the user types, the field triggers an `onChange`, and you update state. After that, React renders the new value back to the field. React defines controlled inputs by this combination of `value` plus `onChange` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

This may sound like a detour, but it has a big advantage: You have full control. You can validate, format, lock, reset, filter, or synchronize values live with other UI elements in real time.

```jsx
import { useState } from 'react';

export default function NameForm() {
  const [name, setName] = useState('');

  return (
    <form>
      <label>
        Name
        <input
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
      </label>

      <p>Current state value: {name}</p>
    </form>
  );
}
```

Here, `name` is the central data source. If `name` is empty, the input field is empty. If `name` is `"Anna"`, the input field shows `"Anna"`.

### Uncontrolled Inputs

For an **uncontrolled input**, the DOM manages the value itself. React only reads the value when you need it, for example, upon submission. You typically use `ref` or `FormData` for this. If you want to set an initial value, you use `defaultValue` or `defaultChecked`, not `value` or `checked` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

```jsx
import { useRef } from 'react';

export default function NameForm() {
  const nameRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name
        <input ref={nameRef} defaultValue="" />
      </label>

      <button type="submit">Submit</button>
    </form>
  );
}
```

Here, React does not know the current text in state. The field “lives by itself” until you read the value out.

### The Most Important Practical Difference

The difference is not just technical but also conceptual:

| Item | Controlled | Uncontrolled |
|---|---|---|
| Data Source | React state | DOM |
| Typical Props | `value`, `checked`, `onChange` | `defaultValue`, `defaultChecked`, `ref` |
| Suitable For | Live validation, dynamic UI, conditional logic | Simple forms, fast data capture |
| Value Access | Always in state | Only when read out |
| Effort | Higher | Lower |

### When to Use Which?

If you want to **validate, format, display, or integrate input with other logic**, controlled inputs are almost always the better choice. This is the most common and typically clearest solution in React.

Uncontrolled inputs are practical for very simple forms where you only need the values on submit. They can also make sense if you want classic HTML behavior.

### Important Rule: Do Not Switch Mid-Lifecycle

React explicitly warns that an input **must not be controlled and uncontrolled at the same time** and **should not switch between the two states** ([`<input>`](https://react.dev/reference/react-dom/components/input)). A typical error, for example:

```jsx
<input value={name} />
```

when `name` is `undefined` at first and becomes a string later. The field starts as uncontrolled, then becomes controlled. That can cause warnings and hard-to-track bugs.

A clean solution is:

```jsx
const [name, setName] = useState('');
```

That way, it is clear from the start: this field is controlled.

### Special Case: Checkboxes and Radios

For text fields you work with `value`, but for checkboxes and radios, what matters is whether they are **checked**. That’s why you use `checked` and `onChange` there ([`<input>`](https://react.dev/reference/react-dom/components/input)).

```jsx
const [accepted, setAccepted] = useState(false);

<input
  type="checkbox"
  checked={accepted}
  onChange={(e) => setAccepted(e.target.checked)}
/>
```

### Visualizing: Data Flow in Controlled vs. Uncontrolled Inputs

```mermaid
flowchart LR
    A[User types] --> B[onChange]
    B --> C[React state is updated]
    C --> D[value/checked rendered back into the field]

    E[User types] --> F[DOM stores the value directly]
    F --> G[Value is read only later]
```

Upper chain: controlled. Lower chain: uncontrolled.

<br><br><br>
## 🗂️ State Handling for Form Data with `useState`

In React, `useState` is the standard way to store local input data. The hook gives you a value and a function for updating. React describes `useState` as a mechanism to add state to a component ([`useState`](https://react.dev/reference/react/useState)).

### Managing a Single Input Field

For a single field, it’s very straightforward:

```jsx
import { useState } from 'react';

export default function EmailField() {
  const [email, setEmail] = useState('');

  return (
    <input
      type="email"
      value={email}
      onChange={(e) => setEmail(e.target.value)}
    />
  );
}
```

Conceptually, always the same loop happens:

1. User types.
2. `onChange` is triggered.
3. `setEmail(...)` stores the new value.
4. React re-renders.
5. The field displays the new state.

React also points out that `onChange` on inputs in React responds immediately on every keystroke ([`<input>`](https://react.dev/reference/react-dom/components/input)). This is ideal for live validation or live display.

### Storing Multiple Fields in an Object

Once a form has multiple fields, it’s usually clearer to keep values in an object:

```jsx
import { useState } from 'react';

export default function RegisterForm() {
  const [formData, setFormData] = useState({
    firstName: '',
    email: '',
    password: '',
    acceptedTerms: false,
    role: 'user',
  });

  function handleChange(e) {
    const { name, type, value, checked } = e.target;

    setFormData((prev) => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value,
    }));
  }

  return (
    <form>
      <input
        name="firstName"
        value={formData.firstName}
        onChange={handleChange}
        placeholder="First name"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Password"
      />

      <label>
        <input
          name="acceptedTerms"
          type="checkbox"
          checked={formData.acceptedTerms}
          onChange={handleChange}
        />
        Accept T&Cs
      </label>

      <select
        name="role"
        value={formData.role}
        onChange={handleChange}
      >
        <option value="user">User</option>
        <option value="admin">Admin</option>
      </select>
    </form>
  );
}
```

This pattern is very popular since you only need **one change handler** for many fields. It works because each field has a `name` attribute, and using `[name]` updates exactly the field in state you want.

### Why the Functional Form of `setState` Makes Sense

In this example, `setFormData((prev) => ...)` is used. This is the functional form of a state update. It's especially useful when deriving the new state from the previous one. React recommends this form for such cases ([`useState`](https://react.dev/reference/react/useState)).

The benefit is that you always use the latest known state, not a potentially stale value.

### `value` for Text Fields, `checked` for Checkboxes

A very common beginner’s mistake is to handle everything with `value`. That doesn’t work cleanly for checkboxes, because there the real status “on/off” is controlled by `checked` ([`<input>`](https://react.dev/reference/react-dom/components/input)).

That’s why this part is important:

```jsx
[type === 'checkbox' ? checked : value]
```

In practice, it’s usually written as:

```jsx
[name]: type === 'checkbox' ? checked : value
```

That way, you handle both cases correctly.

### Textarea and Select Work the Same Way

Both `<textarea>` and `<select>` are controlled in React by combining `value` and `onChange`. React documents both components explicitly in the same way ([`<textarea>`](https://react.dev/reference/react-dom/components/textarea), [`<select>`](https://react.dev/reference/react-dom/components/select)).

```jsx
const [message, setMessage] = useState('');
const [country, setCountry] = useState('de');

<textarea
  value={message}
  onChange={(e) => setMessage(e.target.value)}
/>

<select
  value={country}
  onChange={(e) => setCountry(e.target.value)}
>
  <option value="de">Germany</option>
  <option value="at">Austria</option>
  <option value="ch">Switzerland</option>
</select>
```

### A Good Mental Model

You can remember controlled forms in React like this:

- The input field is just the surface.
- The actual value lives in state.
- Every change goes first through your React logic.
- Only then does the new value appear in the field.

This is exactly why controlled forms are so powerful: You always have full insight and control.

<br><br><br>
## 📤 Processing and Submitting Form Values

Submitting a form seems simple in React, but several important things happen at once. In classic HTML, a form typically reloads the page or sends data to a target URL on submit. In React, you usually intercept this with `onSubmit` and prevent the default behavior with `event.preventDefault()`, so you can process the data yourself. React documents `onSubmit` on the `<form>` element and the option to handle forms in a controlled way ([`<form>`](https://react.dev/reference/react-dom/components/form)).

### Submitting with Controlled Forms

With controlled inputs, all values are already in state. This is very convenient, because you don’t have to “collect” anything on submit.

```jsx
import { useState } from 'react';

export default function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
  });

  function handleChange(e) {
    const { name, value } = e.target;

    setFormData((prev) => ({
      ...prev,
      [name]: value,
    }));
  }

  function handleSubmit(e) {
    e.preventDefault();

    console.log('Form data:', formData);

    // For example, you could call an API here:
    // await fetch('/api/contact', {
    //   method: 'POST',
    //   headers: { 'Content-Type': 'application/json' },
    //   body: JSON.stringify(formData),
    // });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        type="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        placeholder="Message"
      />

      <button type="submit">Send</button>
    </form>
  );
}
```

Here, the benefit is clear: `handleSubmit` gets the data straight from `formData`. You don't have to look in the DOM.

### Submitting with Uncontrolled Forms Using `FormData`

If you use uncontrolled fields or want to work more classically with the form, `FormData` is very handy. The Web API collects the form's field values from the DOM ([`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData)).

```jsx
export default function SimpleForm() {
  function handleSubmit(e) {
    e.preventDefault();

    const formData = new FormData(e.currentTarget);
    const values = Object.fromEntries(formData.entries());

    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue="" />
      <input name="email" type="email" defaultValue="" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

`FormData` is especially useful when you don’t want to manage state for every single field. It’s a good bridge between React and classic form behavior.

### What Typically Happens on Submit

In real applications, submitting almost always follows this pattern:

```mermaid
flowchart TD
    A[User clicks submit] --> B[onSubmit is triggered]
    B --> C[preventDefault stops default reload]
    C --> D[Values are read]
    D --> E[Validation]
    E --> F{Valid?}
    F -- No --> G[Show error messages]
    F -- Yes --> H[Send data]
    H --> I[Handle success or server error]
```

This shows something important: **Submit is never just “button click”** but a small process of data collection, validation, and subsequent handling.

### Prepare Data Before Sending

Often, you don’t send form values 1:1 but prepare them first. For example:

- Trim spaces at the start and end
- Convert numbers
- Convert checkboxes to real booleans
- Set optional fields to `null`
- Combine or rename fields

```jsx
function handleSubmit(e) {
  e.preventDefault();

  const payload = {
    name: formData.name.trim(),
    email: formData.email.trim().toLowerCase(),
    message: formData.message.trim(),
  };

  console.log(payload);
}
```

This is a very useful step as it makes your data more consistent.

### Reset Form After Success

After successful submission, it can make sense to clear the form. With controlled forms, you do that by resetting the state:

```jsx
setFormData({
  name: '',
  email: '',
  message: '',
});
```

With uncontrolled forms, you can instead reset the form itself, e.g. with `e.currentTarget.reset()` or by DOM methods. In React, the state is the source of truth for controlled forms.

### React 19: Forms Can Work With `action` Too

React 19 introduces new possibilities for forms, such as form-based actions on `<form>` and status hooks like `useFormStatus`. However, the fundamentals of inputs, `useState`, `onChange`, and manual validation remain just as important ([`<form>`](https://react.dev/reference/react-dom/components/form), [`useFormStatus`](https://react.dev/reference/react-dom/hooks/useFormStatus)). Especially if you want to validate forms locally or build controlled inputs, you will still use these patterns very often.

<br><br><br>
# ✅ Form Validation

<br><br><br>
## 🛠️ Manual Validation of Inputs with React

Validation means: You check whether the entered data is logically correct and complete. React does not automatically validate your inputs. You can use built-in HTML rules like `required`, `type="email"`, or `minLength`, but with **manual validation in React**, you define which rules apply and when error messages are shown. Browsers provide native validation mechanisms for this, but React deliberately gives you freedom to implement your own logic ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)).

### What Do We Validate At All

Typical checks include:

- Required fields must not be empty
- Email must have a plausible format
- Password needs a minimum length
- Two fields must match, such as password and confirmation
- Numbers must be in a valid range
- Checkboxes must be checked
- Forbidden characters or input lengths

### The Core: A Validation Function

The cleanest approach is almost always to write your own function that checks all the rules and returns an error object.

```jsx
function validate(values) {
  const errors = {};

  if (!values.name.trim()) {
    errors.name = 'Please enter your name.';
  }

  if (!values.email.trim()) {
    errors.email = 'Please enter your email address.';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = 'Please enter a valid email address.';
  }

  if (!values.password) {
    errors.password = 'Please enter a password.';
  } else if (values.password.length < 8) {
    errors.password = 'Password must be at least 8 characters long.';
  }

  return errors;
}
```

The idea behind it is very important:  
You separate **input data** from **error data**.

- `formData` contains what the user has entered.
- `errors` contains what is problematic about it.

### Full Example With Manual Validation

```jsx
import { useState } from 'react';

export default function RegisterForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
  });

  const [errors, setErrors] = useState({});

  function validate(values) {
    const nextErrors = {};

    if (!values.name.trim()) {
      nextErrors.name = 'Please enter your name.';
    }

    if (!values.email.trim()) {
      nextErrors.email = 'Please enter your email address.';
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      nextErrors.email = 'Please enter a valid email address.';
    }

    if (!values.password) {
      nextErrors.password = 'Please enter a password.';
    } else if (values.password.length < 8) {
      nextErrors.password = 'Password must be at least 8 characters long.';
    }

    return nextErrors;
  }

  function handleChange(e) {
    const { name, value } = e.target;

    setFormData((prev) => {
      const nextValues = { ...prev, [name]: value };
      setErrors(validate(nextValues));
      return nextValues;
    });
  }

  function handleSubmit(e) {
    e.preventDefault();

    const nextErrors = validate(formData);
    setErrors(nextErrors);

    if (Object.keys(nextErrors).length > 0) {
      return;
    }

    console.log('Form is valid:', formData);
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="name">Name</label>
        <input
          id="name"
          name="name"
          value={formData.name}
          onChange={handleChange}
          aria-invalid={errors.name ? 'true' : 'false'}
          aria-describedby={errors.name ? 'name-error' : undefined}
        />
        {errors.name && <p id="name-error">{errors.name}</p>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          name="email"
          type="email"
          value={formData.email}
          onChange={handleChange}
          aria-invalid={errors.email ? 'true' : 'false'}
          aria-describedby={errors.email ? 'email-error' : undefined}
        />
        {errors.email && <p id="email-error">{errors.email}</p>}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input
          id="password"
          name="password"
          type="password"
          value={formData.password}
          onChange={handleChange}
          aria-invalid={errors.password ? 'true' : 'false'}
          aria-describedby={errors.password ? 'password-error' : undefined}
        />
        {errors.password && <p id="password-error">{errors.password}</p>}
      </div>

      <button type="submit">Register</button>
    </form>
  );
}
```

Several good patterns are shown here simultaneously:

- The values live in `formData`
- The errors reside in `errors`
- On change, the data is re-validated
- On submit, a complete validation is run again
- `noValidate` disables native browser messages if you want to use your own validation UI ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation))

### When to Validate?

That's an important design question. There are three common timings:

| Timing | Meaning | Typical Use |
|---|---|---|
| While typing (`onChange`) | Immediate feedback | good for simple rules |
| On field blur (`onBlur`) | Show error when the field has actually been used | often more pleasant for users |
| On submit (`onSubmit`) | Full validation before submit | always needed |

If you validate on `onChange`, users get very quick feedback. That’s good but may be annoying if errors show too early. That’s why developers often use an additional **touched state**.

### Do Not Show Errors Too Early: `touched`

A user shouldn’t see right from the first render: “Name missing,” “Email missing,” “Password missing.” That feels unfriendly. That’s why we usually store which fields have been “touched,” i.e., focused at least once or changed.

```jsx
const [touched, setTouched] = useState({
  name: false,
  email: false,
  password: false,
});

function handleBlur(e) {
  const { name } = e.target;
  setTouched((prev) => ({ ...prev, [name]: true }));
}
```

You then show error messages only if a field has been touched or if the form was submitted. This greatly improves user experience.

### Important: Client Validation Does Not Replace Server Validation

Even if your React form validates perfectly, security checks should **never be done only in the browser**. Users can manipulate JavaScript, send requests manually, or bypass validation. Therefore, the server must also check all important rules. Client-side validation is mainly for user experience and quick feedback.

<br><br><br>
## 📏 Implementing Validation Rules and Error Messages

Validation is not just about “true or false.” Good forms need **clear rules** and **understandable error messages**. Both together determine whether a form is pleasant or frustrating.

### Formulate Good Validation Rules

A rule should always be logically clear. Examples:

- “This field is required.”
- “The email address must look valid.”
- “Password must be at least 8 characters.”
- “Birthday may not be in the future.”
- “Confirmation must match the password.”

These rules should be formulated as close to your business domain as possible. A registration form has different rules from a search form. Not every field needs maximum strictness.

### Field-Specific Errors Are Better Than Global Errors

Whenever possible, each error message should appear directly at the affected field. That lets the user immediately understand:

- **where** the problem is
- **what** is wrong
- **how** to fix it

Instead of just showing “Form invalid” at the top, it’s better to display:

- under the name field: “Please enter your name.”
- under the email field: “Please enter a valid email address.”

You can still use global errors, though, for problems not related to a single field, such as: “Saving was not possible at this time.”

### Error Messages Should Be Clear and Helpful

Bad error message:

> Invalid input

Better error message:

> Email address must contain an `@` and a domain.

Even better is often a combination of clarity and brevity:

> Please enter a valid email address.

The message should be understandable, not patronizing or technical.

### Example: Defining Rules and Messages Together

```jsx
function validate(values) {
  const errors = {};

  if (!values.username.trim()) {
    errors.username = 'Please provide a username.';
  } else if (values.username.trim().length < 3) {
    errors.username = 'Username must be at least 3 characters long.';
  }

  if (!values.email.trim()) {
    errors.email = 'Please enter your email address.';
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
    errors.email = 'Please enter a valid email address.';
  }

  if (!values.password) {
    errors.password = 'Please enter a password.';
  } else if (values.password.length < 8) {
    errors.password = 'Password must be at least 8 characters long.';
  }

  if (values.password !== values.confirmPassword) {
    errors.confirmPassword = 'Passwords do not match.';
  }

  return errors;
}
```

Here you can see well how each rule is paired directly with a suitable message.

### Sensible Combination of HTML Rules and React Logic

Even if you validate manually, you can additionally use HTML attributes. Attributes like `required`, `minLength`, `maxLength`, `pattern`, or `type="email"` are part of native HTML validation ([Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)). In React, you can set them for extra semantic information, even when displaying your own error messages.

```jsx
<input
  name="email"
  type="email"
  required
  value={formData.email}
  onChange={handleChange}
/>
```

That has two benefits:

First, the field describes on the HTML layer what is expected. Second, it helps with accessibility, browser behavior, and general semantics. But if you want to display only your own errors, you often use `noValidate` so browser popups don't show alongside yours.

### Conditionally Rendering Error Messages

In React, you usually only show messages if there actually is an error:

```jsx
{errors.email && <p id="email-error">{errors.email}</p>}
```

That is simple, clear, and easy to read. The interface stays clean until it really needs to give feedback.

### Visual and Semantic Error Markup

An error should not only be visible visually but also be semantically recognizable. For this, there are attributes like `aria-invalid` and `aria-describedby`, which help assistive technologies associate the input and its error ([`aria-invalid`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid), [`aria-describedby`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)).

```jsx
<input
  id="email"
  name="email"
  value={formData.email}
  onChange={handleChange}
  aria-invalid={errors.email ? 'true' : 'false'}
  aria-describedby={errors.email ? 'email-error' : undefined}
/>

{errors.email && <p id="email-error">{errors.email}</p>}
```

This is especially important because good forms should not just “function,” but be understandable and accessible.

### Keep Rules Centralized Rather Than Scattered

A very good practice is not to scatter validation logic throughout your JSX, `onChange`, `onSubmit`, and CSS. Better is:

- a central `validate` function
- a unified `errors` object
- clear display right at the field

This makes your code more maintainable, testable, and extensible.

<br><br><br>
## 🚫 Handling Invalid Form States Effectively

A form is not just “valid” or “invalid.” In practice, there are many in-between states:

- still empty
- partially filled
- individual fields faulty
- in the process of validation
- in the process of submitting
- rejected by the server
- successfully submitted

Handling these states cleanly is the difference between a raw form and a truly good user interface.

### Invalid Does Not Mean: Just Block Everything Without Explaining

A common error is to simply disable the submit button without making it clear why the form cannot be submitted. This is often frustrating for users. If you disable a button, it should still be clear:

- which fields are problematic
- which rules were violated
- what the next step should be

A disabled button can be useful, but not as the only feedback.

### Show Errors on the Field, Not Just Globally

When a form is invalid, feedback should be as close to the cause as possible. A red border alone is often not enough. A combination of

- visual cue
- clear error message
- semantic marking

is much better.

```jsx
<input
  name="password"
  type="password"
  value={formData.password}
  onChange={handleChange}
  aria-invalid={errors.password ? 'true' : 'false'}
/>

{errors.password && <p>{errors.password}</p>}
```

### Do Not Show All Errors Up Front On First Render

Starting a blank form with multiple red error messages feels harsh and unfriendly. That’s why it’s often better to:

- only show field errors after `onBlur`
- or after the first submit attempt
- or during typing for critical rules, but in moderation

This staggered approach is crucial so forms work “with the user,” not against them.

### Do Not Erase Inputs On Errors

If a form is invalid, you should **not** reset the entered values. Otherwise the user has to type everything again. That is one of the most frustrating form mistakes ever.

Good handling means:

- values are retained
- only errors are shown
- user can correct just what's wrong

Especially controlled forms make this easy, because state always holds the latest input.

### On Submit: Cancel Only, Do Not Break the UI

On submit, your code should typically look like this:

```jsx
function handleSubmit(e) {
  e.preventDefault();

  const nextErrors = validate(formData);
  setErrors(nextErrors);

  if (Object.keys(nextErrors).length > 0) {
    return;
  }

  // only submit here
}
```

This means: if the form is invalid, submission is canceled, but the user interface remains stable. All input remains visible. That’s exactly how it should be.

### Also Handle Server-Side Errors

There are errors you can’t be sure of client-side, such as:

- “This email is already registered”
- “Username is taken”
- “Token expired”
- “Saving failed on the server”

Therefore, you should often have a general error state in addition to `errors` for field-specific errors:

```jsx
const [serverError, setServerError] = useState('');
```

Then, for example, you can display a general message above the form if the server rejects the submission.

### Treat Pending States Cleanly

A form is also in a special state when it's being submitted. In React 19, there are new form status features like `useFormStatus` for form-based actions ([`useFormStatus`](https://react.dev/reference/react-dom/hooks/useFormStatus)). Regardless, the key principles remain:

- Show that submission is in progress
- Prevent accidental multiple submits
- Help the user understand what's happening

Typical UI measures:

- Temporarily disable the submit button
- Change labeling, e.g., “Sending…”
- Show spinner or status info

### Set Focus Sensibly

If a form is submitted invalidly, it helps a lot to focus the first errored field or at least make it very clear where the issues are. This greatly improves usability, especially for longer forms or keyboard-only users.

### A Robust Mental Model for Invalid States

A good React form keeps four things separate:

| Area | Purpose |
|---|---|
| `formData` | current values |
| `errors` | field-specific validation problems |
| `touched` or `submitted` | when errors should be shown |
| `isSubmitting` or form status | whether currently submitting |

If you keep these concerns cleanly separated, your forms will be much more understandable. Then your code always knows:

- **What did the user input?**
- **What is wrong with it?**
- **Should the error already be visible?**
- **Is the form currently being submitted or not?**

This exact separation makes forms in React stable, predictable, and easy to maintain.