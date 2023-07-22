**DialogAddBook Component Documentation**

The `DialogAddBook` component is a dialog box that allows users to add a new book entry. It is built using the Material-UI library and includes various form fields for user input. The component handles form validation and data submission to Firebase Firestore.

```jsx
import { useState, useEffect } from 'react';
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
import Dialog from '@mui/material/Dialog';
import DialogActions from '@mui/material/DialogActions';
import DialogContent from '@mui/material/DialogContent';
import DialogContentText from '@mui/material/DialogContentText';
import DialogTitle from '@mui/material/DialogTitle';
import Typography from '@mui/material/Typography';
import Snackbar from '@mui/material/Snackbar';
import MuiAlert from '@mui/material/Alert';
import { FormControl, FormControlLabel, InputLabel, MenuItem, Switch, Select } from '@mui/material';
import { useAuth } from '../firebase/auth';
import { addBook } from '../firebase/firestore-book';
import ErrorDialog from './ErrorDialog';
```

### Props

- `addDialogState`: A boolean prop that determines whether the dialog is open or closed.
- `handleClose`: A function prop to handle closing the dialog.

### State

- `snackbarOpen`: A boolean state that determines whether the success snackbar is open or closed.
- `errorDialogOpen`: A boolean state that determines whether the error dialog is open or closed.
- `errorMessage`: A string state that holds the error message to be displayed in the error dialog.
- `email`: A string state that holds the email input value.
- `name`: A string state that holds the name input value.
- `initial`: A string state that holds the initial input value.
- `npwp`: A string state that holds the NPWP (Nomor Pokok Wajib Pajak) input value.
- `switchBookEmail`: A boolean state that determines whether the switch for using the user's email is checked or not.
- `emailFieldEnabled`: A boolean state that determines whether the email field is enabled or disabled based on the `switchBookEmail` state.
- `formError`: A boolean state that indicates whether there is a form validation error.
- `selectedCompanyType`: A string state that holds the selected company type from the dropdown menu.
- `logoFile`: A File object state that holds the selected logo image file.
- `companyTypes`: An array that contains available company types as strings.
- `authUser`: A user object state obtained from the `useAuth` hook provided by Firebase.

### Function: `resetAddBookForm()`

This function resets all the form fields and closes the dialog.

### Function: `validateEmail(sample: string) => boolean`

This function performs regular expression-based email validation on the given `sample` string and returns a boolean indicating whether the email is valid.

### Function: `validateLogo(selectedFile: File) => boolean`

This function validates the selected logo file based on its size and type. It returns a boolean indicating whether the logo file is valid.

### Function: `validateForm(nameSample, emailSample, typeSample, initialSample, logoSample) => boolean`

This function validates the complete form based on the provided input samples. It checks if the name, email, initial, and selected company type are not empty and if the logo is valid. It returns a boolean indicating whether the form is valid.

### Function: `handleNameChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the name input field and updates the `name` state accordingly.

### Function: `handleCompanyTypeChange(event: React.ChangeEvent<{ value: unknown }>)`

This function handles the change event for the company type dropdown menu and updates the `selectedCompanyType` state accordingly.

### Function: `handleInitialChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the initial input field and updates the `initial` state accordingly.

### Function: `handleNpwpChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the NPWP input field and updates the `npwp` state accordingly.

### Function: `handleSwitcedEmailChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the email switch and updates the `switchBookEmail`, `email`, and `emailFieldEnabled` states accordingly.

### Function: `handleEmailChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the email input field and updates the `email` state accordingly.

### Function: `handleCloseSnackbar()`

This function handles closing the success snackbar by setting the `snackbarOpen` state to `false`.

### Function: `handleSnackbar()`

This function handles opening the success snackbar by setting the `snackbarOpen` state to `true`.

### Function: `handleOpenErrorDialog(message: string)`

This function handles opening the error dialog by setting the `errorDialogOpen` state to `true` and updating the `errorMessage` state with the provided message.

### Function: `handleCloseErrorDialog()`

This function handles closing the error dialog by setting the `errorDialogOpen` state to `false`.

### Function: `convertToLogoFile(defaultLogoPath: string) => Promise<File

 | null>`

This function converts the default logo path to a File object and returns it as a promise. If the default logo file cannot be fetched or converted, it returns `null`.

### Function: `handleLogoChange(event: React.ChangeEvent<HTMLInputElement>)`

This function handles the change event for the logo input field and updates the `logoFile` state accordingly. If no file is selected, it sets the default logo file as the `logoFile`.

### Function: `handleSubmit() => Promise<void>`

This function handles the form submission. It validates the form using `validateForm()` and performs the following steps:
- If the form is valid, it logs the book's data and sends the book data to Firebase Firestore using the `addBook` function from `../firebase/firestore-book`.
- If successful, it opens the success snackbar, resets the form, and closes the dialog.
- If there is an error, it opens the error dialog and displays the error message.

### JSX Structure

The `DialogAddBook` component renders a Material-UI Dialog with various form fields and buttons for user input. It also includes a success snackbar and an error dialog for displaying messages.

Please note that this documentation assumes some context provided by the surrounding application, such as the `useAuth` hook, Firebase Firestore setup, and other custom components (`ErrorDialog`, `addBook`, etc.). The component's functionality may depend on these dependencies and their implementation in the broader application context.

## HIGHLIGHT: useEffect to set default logo
The `useEffect` hook in React allows you to perform side effects in your functional components. Side effects are actions that affect the state or DOM of your component and typically include operations like fetching data, subscribing to event listeners, or setting up timers.

In the given code snippet, the `useEffect` hook is used to set the default logo when the component (`DialogAddBook`) mounts. It ensures that the default logo is fetched and set as the initial value for the `logoFile` state when the component is first rendered.

Here's a deeper explanation of the `useEffect` code:

```jsx
useEffect(() => {
  // The effect function runs after the component renders for the first time (mounts).
  
  // The effect function is asynchronous, meaning it can use the "await" keyword.
  const getDefaultLogo = async () => {
    // The "convertToLogoFile" function is called to fetch and convert the default logo to a File object.
    // It takes the "DEFAULT_LOGO" path as an argument.
    const defaultLogoFile = await convertToLogoFile(DEFAULT_LOGO);
    
    // The "defaultLogoFile" may be either a File object or null (if fetching/conversion failed).
    // If it exists (not null), set it as the initial value for the "logoFile" state.
    if (defaultLogoFile) {
      setLogoFile(defaultLogoFile);
    }
  };
  
  // Call the "getDefaultLogo" function inside the effect to execute the logo retrieval process.
  getDefaultLogo();
}, [addDialogState]);
```

Explanation of the dependencies array `[addDialogState]`:

The `useEffect` hook accepts a second argument, an array of dependencies. This argument is optional but is often used to specify when the effect should run. If the dependencies array is provided, the effect will run only when any of the dependencies change between renders. If the array is empty (`[]`), the effect will run only once after the initial render.

In the given code, the `useEffect` hook is provided with `[addDialogState]` as the dependencies array. This means that the effect will be triggered and run again whenever the `addDialogState` prop changes. If the `addDialogState` prop is updated from the parent component (where this component is used), the effect will re-run.

The purpose of using `[addDialogState]` as the dependency is to ensure that the default logo is fetched and set only when the dialog is opened for the first time. The `addDialogState` prop likely controls the visibility of the dialog, and setting the default logo when the dialog is opened ensures that it's fetched and set at the right moment, avoiding unnecessary requests or potential conflicts.

In summary, the `useEffect` hook in this code snippet fetches the default logo when the `DialogAddBook` component is mounted (rendered for the first time) and sets it as the initial value for the `logoFile` state. The `addDialogState` prop is used as a dependency to control when the effect should be triggered, ensuring that the default logo is fetched only when the dialog is opened for the first time.

This method is needed since the DialogAddBook is only a component. 
Meanwhile I need to set the default logo each time the user want to add book by clicking the Add button. 
Since this is only a component when it becoming visible after the users click the add button it is not activate the useEffect since the rendered page is not unmounted and remounted.

Therefore, I need to use the `[addDialogState]` which the value is determined by the user when they clicked the add Button.
When it change onto `addDialogState = true` then the useEffect will also activated and set the default logo.


## FAILED TO ACT? handleLogoChange
This is because when the user left the input for the file on image for logo empty it will stays null. 
It is not even activated the function since basically nothing is changed. 
This is why you will need the useEffect hook to ensure the default logo is loaded.

**NOTE**: The logo image must be set to be blob or file before uploaded onto Firebase cloud storage.

## useEffect and handleLogoChange Async Nature
The issue with the `defaultLogo` being a Promise instead of a File is due to the asynchronous nature of the `convertToLogoFile` function, which uses `fetch` to retrieve the default logo file from the given URL. Since `fetch` returns a Promise that resolves to a Response object, you need to use `await` to wait for the response and extract the Blob to create the File object.

To fix this issue, you can update the `convertToLogoFile` function to use `await` when fetching and converting the default logo to a Blob. Here's the updated function:

```jsx
const convertToLogoFile = async (defaultLogoPath) => {
    try {
        const response = await fetch(defaultLogoPath);
        const logoBlob = await response.blob();
        return new File([logoBlob], 'budget.png', { type: 'image/png' });
    } catch (error) {
        console.error("Failed to fetch and convert default logo path to Blob:", error);
        // just return the logoFile to its default which is null
        return null;
    }
};
```

With this modification, the `convertToLogoFile` function will now return a `File` object once it resolves the Promise, and the `defaultLogo` will be correctly initialized as a `File`, allowing you to use it as the default logo when the component mounts.

Remember that since `convertToLogoFile` is an asynchronous function, you should `await` its result when setting the `defaultLogo` state. In your component, you can do this inside a `useEffect` hook as follows:

```jsx
useEffect(() => {
    const getDefaultLogo = async () => {
        const defaultLogoFile = await convertToLogoFile(DEFAULT_LOGO);
        if (defaultLogoFile) {
            setLogoFile(defaultLogoFile);
        }
    };
    getDefaultLogo();
}, [addDialogState]);
```

This way, the `defaultLogo` state will be set to the `File` object once the `convertToLogoFile` function resolves, and you can use it as the default logo for your book.