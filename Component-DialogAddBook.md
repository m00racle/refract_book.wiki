# Component: DialogAddBook

This component represents a dialog for adding a new book. It utilizes various Material-UI components such as `Button`, `TextField`, `Dialog`, `FormControl`, `Switch`, `Select`, etc.

## Full Code:

```jsx
import { useState } from 'react';
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
import Dialog from '@mui/material/Dialog';
import DialogActions from '@mui/material/DialogActions';
import DialogContent from '@mui/material/DialogContent';
import DialogContentText from '@mui/material/DialogContentText';
import DialogTitle from '@mui/material/DialogTitle';
import { FormControl, FormControlLabel, InputLabel, MenuItem, Switch, Select } from '@mui/material';

export default function DialogAddBook({ addDialogState, handleClose }) {
    // State for managing form inputs and dialog visibility
    const [email, setEmail] = useState('');
    const [name, setName] = useState('');
    const [address, setAddress] = useState('');
    const [npwp, setNpwp] = useState('');
    const [switchBookEmail, setSwitchBookEmail] = useState(false);
    const [emailFieldEnabled, setEmailFieldEnabled] = useState(true);
    const [formError, setFormError] = useState(false);
    const [selectedCompanyType, setSelectedCompanyType] = useState('');
    const companyTypes = ['Perorangan', 'Firma', 'Komanditer', 'Perseroan'];

    // Function to reset the form and close the dialog
    const resetAddBookForm = () => {
        setName('');
        setEmail('');
        setEmailFieldEnabled(true);
        setSwitchBookEmail(false);
        setFormError(false);
        setAddress('');
        setNpwp('');
        setSelectedCompanyType('');
        handleClose();
    };

    // Function to validate an email using regular expressions
    const validateEmail = (sample) => {
        const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        return emailRegex.test(sample);
    };

    // Function to validate the form inputs
    const validateForm = (nameSample, emailSample, typeSample) => {
        return (
            nameSample.trim() !== '' &&
            validateEmail(emailSample) &&
            companyTypes.includes(typeSample)
        );
    };

    // Event handlers for input changes
    const handleNameChange = (event) => {
        setName(event.target.value);
    };

    const handleCompanyTypeChange = (event) => {
        setSelectedCompanyType(event.target.value);
    };

    const handleAddressChange = (event) => {
        setAddress(event.target.value);
    };

    const handleNpwpChange = (event) => {
        setNpwp(event.target.value);
    };

    const handleSwitcedEmailChange = (event) => {
        setSwitchBookEmail(event.target.checked);
        if (switchBookEmail) {
            setEmail('');
            setEmailFieldEnabled(true);
        } else {
            setEmail('default@gmail.com');
            setEmailFieldEnabled(false);
        }
    };

    const handleEmailChange = (event) => {
        setEmail(event.target.value);
    };

    const handleSubmit = () => {
        if (validateForm(name, email, selectedCompanyType)) {
            console.log("nama perusahan:", name);
            console.log("email perusahaan: ", email);
            console.log("Alamat: ", address);
            console.log("Tipe Perusahaan: ", selectedCompanyType);
            console.log("NPWP: ", npwp);
            resetAddBookForm();
        } else {
            setFormError(true);
            return;
        }
    };

    return (
        <div>
            <Dialog open={addDialogState} onClose={resetAddBookForm}>
                <DialogTitle>Add New Book</DialogTitle>
                
                <DialogContent>
                    <DialogContentText>
                        Provide the

 data for the new book
                    </DialogContentText>
                    <TextField 
                        autoFocus
                        margin='dense'
                        id='bookname'
                        label="Nama Perusahaan"
                        type='text'
                        fullWidth
                        variant='standard'
                        required
                        value={name}
                        onChange={handleNameChange}
                        error={formError && name.trim() === ''}
                        helperText={formError && name.trim() === '' ? "Harus diisi" : ""}
                    />
                    <TextField 
                        margin='dense'
                        id='useremail'
                        label="Email Perusahaan"
                        type='email'
                        fullWidth
                        variant='standard'
                        required
                        value={email}
                        onChange={handleEmailChange}
                        disabled={!emailFieldEnabled}
                        error={formError && !validateEmail(email)}
                        helperText={formError && !validateEmail(email) ? "format email salah (saran: pakai email user)" : "isi email perusahaan atau pilih email user"}
                    />
                    <FormControlLabel label="pakai email user" control={<Switch onChange={handleSwitcedEmailChange}/>} />
                    <TextField 
                        id='address-multiline'
                        label="Alamat Perusahaan"
                        fullWidth
                        multiline
                        value={address}
                        onChange={handleAddressChange}
                    />
                    <FormControl 
                        fullWidth
                        error={formError && !companyTypes.includes(selectedCompanyType)}
                        sx={{marginY: "1em"}}
                    >
                        <InputLabel id="select-company-type-label">Pilih Tipe Perusahaan:</InputLabel>
                        <Select
                            labelId="select-company-type-label"
                            id='company-type-selected'
                            value={selectedCompanyType}
                            onChange={handleCompanyTypeChange}
                        >
                            {companyTypes.map((companyType, index) => (
                                <MenuItem key={index} value={companyType}>
                                    {companyType}
                                </MenuItem>
                            ))}
                        </Select>
                    </FormControl>
                    <TextField 
                        margin='dense'
                        id='npwp'
                        label="NPWP Perusahaan"
                        fullWidth
                        type='text'
                        variant='standard'
                        value={npwp}
                        onChange={handleNpwpChange}
                    />
                </DialogContent>
                <DialogActions>
                    <Button onClick={resetAddBookForm}>Cancel</Button>
                    <Button onClick={handleSubmit}>Submit</Button>
                </DialogActions>
            </Dialog>
        </div>
    );
}
```

## Component Structure

The component structure is as follows:
- `useState` hook is used to manage the state of form inputs and dialog visibility.
- The component exports a default function component that receives `addDialogState` and `handleClose` as props.
- The `resetAddBookForm` function is responsible for resetting the form fields and closing the dialog.
- The `validateEmail` function uses regular expressions to validate an email format.
- The `validateForm` function checks if the form inputs are valid (non-empty name, valid email, and selected company type).
- Event handlers are defined for various input changes, such as `handleNameChange`, `handleCompanyTypeChange`, `handleAddressChange`, `handleNpwpChange`, `handleSwitcedEmailChange`, and `handleEmailChange`.
- The `handleSubmit` function is called when the submit button is clicked. It performs form validation and logs the form data to the console. If the form is valid, it calls `resetAddBookForm` to reset the form fields and close the dialog.
- The `Dialog` component is used

 to display the add book dialog. It receives `addDialogState` as the `open` prop and `resetAddBookForm` as the `onClose` prop.
- Inside the `Dialog`, there is a `DialogTitle` displaying "Add New Book".
- The `DialogContent` contains a `DialogContentText` component with a description of the data to provide for the new book.
- Multiple `TextField` components are used for inputs such as the company name, email, address, NPWP, etc. They are controlled by the respective state variables and have error handling and helper text based on form validation.
- The email input field has an associated `FormControlLabel` and `Switch` component to toggle the use of a user's email.
- A `FormControl` component with a `Select` component is used for selecting the company type. The available options are dynamically generated from the `companyTypes` array.
- The `DialogActions` contain cancel and submit buttons, which call the respective functions when clicked.
