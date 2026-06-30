# Individual Learning Phase: Registration Form with React 19 and Manual Validation

## Your Goal

You will build a practical registration form for a workshop in React 19.
You will first work with an uncontrolled form, then convert it into a controlled form, and finally add manual validation with appropriate error messages and sensible behavior for invalid inputs.

## What you need

- A running React 19 environment, e.g., with Vite
- An editor
- A browser with DevTools
- Basic knowledge of components, events, and `useState`

## Schedule

- 10 minutes: Prepare project and create UI
- 20 minutes: Implement Uncontrolled Form
- 25 minutes: Implement Controlled Form with `useState`
- 25 minutes: Submit form and process data
- 25 minutes: Add manual validation and error messages
- 15 minutes: Improve invalid states, test, and clean up

## Basic Tasks

### Task 1:

Build the basic form structure **Goal:** You create a realistic form interface as a starting point for all further tasks.

**Assignment:**
Create a `WorkshopRegistration` component and integrate it into your App.
Create a form with at least these fields:

- First Name
- Last Name
- Email
- Number of Participants
- Type of Participation as a Select, e.g., `on-site` or `online`
- Message as a Textarea
- Checkbox for data privacy consent

Also add:

- A form heading
- A submit button
- An area below the form for feedback or output

Ensure clean labeling with `label` and meaningful `name` attributes.

**Expected Result / Target State:**
You see a fully built form with all fields and a clear layout. There is still no or only minimal logic.

### Task 2:

Test Uncontrolled Form **Goal:** You work practically with an uncontrolled form and read values only upon submission.

**Assignment:**
First, implement the form as an uncontrolled form.
Do not use central `useState` management for all inputs. Read the values only in the submit handler, e.g., via the form element and `FormData`.

Upon submission, the following should happen:

- The default form action is prevented.
- All current field values are read out.
- The values are output to the console.
- A concise summary is displayed below the form.

Test at least these cases:

- Empty fields
- Filled fields
- Checkbox activated and not activated

**Expected Result / Target State:**
You can submit the form and receive the entered values without controlling each input with `useState`.

### Task 3:

Switch form to Controlled Inputs **Goal:** You manage all form values centrally with React State.

**Assignment:**
Convert the form into a controlled form.
For this, create a state for the form data, e.g., as an object with all fields. Connect all inputs with `value` or `checked` and update the values via `onChange`.

Make sure you:

- Bind text fields correctly with `value`
- Control the select correctly
- Use the textarea in a controlled manner
- Control the checkbox via `checked`
- Use a common change handler for multiple fields if possible

Additionally, display the current form data below the form as a live preview.

**Expected Result / Target State:**
All inputs are controlled by React State. Changes in the form immediately appear in the live preview.

### Task 4:

Process and submit form data **Goal:** You specifically process the values upon submission.

**Assignment:**
Add a submit handler for the controlled form.
Upon submission, you should:

- Prevent the default action
- Convert the form data into a readable object
- Display a summary for the user
- Indicate a successful submission state in the UI

Structure the output to appear realistic, for example:

- "Thank you, Max Mustermann. Your registration for 2 people has been saved."
- Additionally, a list of the submitted data

Optionally, you can create a `submittedData` state to distinguish between current inputs and recently submitted data.

**Expected Result / Target State:**
After submission, a clear confirmation with the recently submitted values appears.

### Task 5:

Implement manual validation and invalid states **Goal:** You validate inputs yourself, display error messages, and handle invalid form states appropriately.

**Assignment:**
Add manual validation for the form. Implement at least these rules:

- First Name is required
- Last Name is required
- Email is required and must have a valid format
- Number of Participants must be at least `1`
- Message must be at least `10` characters long
- Data privacy consent must be activated

Create a state for errors and display error messages directly next to the respective field.
Ensure that the form is not successfully submitted if data is invalid.

Also add sensible behavior for invalid states:

- Disable the submit button if central conditions are not met
  or
- Validate only on submission and then re-validate on changes

Specifically test several erroneous combinations.

**Expected Result / Target State:**
Invalid inputs are detected, appropriate error messages are displayed, and successful submission is only possible with valid data.

## Extension Tasks

### Extension Task 1: Extract validation logic

**Goal:** You structure your form logic more cleanly and separate validation from the UI.

**Assignment:**
Extract the validation rules into a separate function, e.g., `validateForm(formData)`.
The function should return an error object that you use in the form.

Check if your submit handler and change handler become clearer as a result.

**Expected Result / Target State:**
Your component is more readable, and validation is defined in a central place.

### Extension Task 2: Mark fields as erroneous only after interaction

**Goal:** You improve user guidance in the form.

**Assignment:**
Add a `touched` state or a similar solution.
Display error messages only when you have already focused on a field and then left or changed it.

Make sure that errors are not immediately visible everywhere on first load.

**Expected Result / Target State:**
Error messages appear more targeted and seem more user-friendly.

### Extension Task 3: Reset form after successful submission

**Goal:** You add a complete conclusion to the form process.

**Assignment:**
After successful submission, reset all fields to meaningful initial values.
Ensure that error states, success message, and live preview are also handled consistently.

Then re-check the entire process:

- Fill out form
- Submit successfully
- See form reset
- Be able to fill out again

**Expected Result / Target State:**
After a successful submit, the form restarts cleanly, without old errors or conflicting states.

## Important Notes

- Work step-by-step and test after each task.
- Build the basic functionality first, then add validation and refinements.
- Pay special attention to the difference between `value` and `checked`.
- Also check edge cases, e.g., empty inputs, spaces, invalid email addresses, and unchecked checkboxes.
- Keep your state structure as simple as possible.
- Name states, handlers, and fields consistently.

## Reflection Questions

- How did you most clearly recognize the difference between Controlled and Uncontrolled Inputs in the code?
- What advantages did you find with the controlled form compared to the uncontrolled version?
- At which point was the validation logic most prone to errors?
- How did you prevent invalid data from being successfully submitted?
- Which parts of your solution would you simplify or extract next in a larger form?

---