## Full Code

```jsx
import { useState } from 'react';
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
import Dialog from '@mui/material/Dialog';
import DialogActions from '@mui/material/DialogActions';
import DialogContent from '@mui/material/DialogContent';
import DialogContentText from '@mui/material/DialogContentText';
import DialogTitle from '@mui/material/DialogTitle';
import Typography from '@mui/material/Typography';
import { FormControl, FormControlLabel, InputLabel, MenuItem, Switch, Select } from '@mui/material';

/**
 * DialogAddBook Component
 * @param {boolean} addDialogState - Determines whether the dialog is open or closed
 * @param {function} handleClose - Callback function to handle the close event of the dialog
 */
export default function DialogAddBook({ addDialogState, handleClose }) {
  // State variables for form fields and form validation
  const [email, setEmail] = useState('');
  const [name, setName] = useState('');
  const [address, setAddress] = useState('');
  const [npwp, setNpwp] = useState('');
  const [switchBookEmail, setSwitchBookEmail] = useState(false);
  const [emailFieldEnabled, setEmailFieldEnabled] = useState(true);
  const [formError, setFormError] = useState(false);
  const [selectedCompanyType, setSelectedCompanyType] = useState('');
  const companyTypes = ['Perorangan', 'Firma', 'Komanditer', 'Perseroan'];

  /**
   * Resets the add book form and closes the dialog
   */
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

  /**
   * Validates the email format using a regular expression
   * @param {string} sample - Email address to validate
   * @returns {boolean} - Returns true if the email is valid, false otherwise
   */
  const validateEmail = (sample) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(sample);
  };

  /**
   * Validates the form fields
   * @param {string} nameSample - Name value to validate
   * @param {string} emailSample - Email value to validate
   * @param {string} typeSample - Company type value to validate
   * @returns {boolean} - Returns true if the form is valid, false otherwise
   */
  const validateForm = (nameSample, emailSample, typeSample) => {
    return (
      nameSample.trim() !== '' &&
      validateEmail(emailSample) &&
      companyTypes.includes(typeSample)
    );
  };

  /**
   * Event handler for name field change
   * @param {object} event - Event object
   */
  const handleNameChange = (event) => {
    setName(event.target.value);
  };

  /**
   * Event handler for company type field change
   * @param {object} event - Event object
   */
  const handleCompanyTypeChange = (event) => {
    setSelectedCompanyType(event.target.value);
  };

  /**
   * Event handler for address field change
   * @param {object} event - Event object
   */
  const handleAddressChange = (event) => {
    setAddress(event.target.value);
  };

  /**
   * Event handler for NPWP field change
   * @param {object} event - Event object
   */
 

 const handleNpwpChange = (event) => {
    setNpwp(event.target.value);
  };

  /**
   * Event handler for "Switch Book Email" toggle change
   * @param {object} event - Event object
   */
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

  /**
   * Event handler for email field change
   * @param {object} event - Event object
   */
  const handleEmailChange = (event) => {
    setEmail(event.target.value);
  };

  /**
   * Handles the form submission
   */
  const handleSubmit = () => {
    if (validateForm(name, email, selectedCompanyType)) {
      console.log('nama perusahan:', name);
      console.log('email perusahaan: ', email);
      console.log('Alamat: ', address);
      console.log('Tipe Perusahaan: ', selectedCompanyType);
      console.log('NPWP: ', npwp);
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
            Provide the data for the new book
          </DialogContentText>
          <TextField
            autoFocus
            margin="dense"
            id="bookname"
            label="Nama Perusahaan"
            type="text"
            fullWidth
            variant="standard"
            required
            value={name}
            onChange={handleNameChange}
            error={formError && name.trim() === ''}
            helperText={formError && name.trim() === '' ? 'Harus diisi' : ''}
          />
          <TextField
            margin="dense"
            id="useremail"
            label="Email Perusahaan"
            type="email"
            fullWidth
            variant="standard"
            required
            value={email}
            onChange={handleEmailChange}
            disabled={!emailFieldEnabled}
            error={formError && !validateEmail(email)}
            helperText={
              formError && !validateEmail(email)
                ? 'format email salah (saran: pakai email user)'
                : 'isi email perusahaan atau pilih email user'
            }
          />
          <FormControlLabel
            label="pakai email user"
            control={<Switch onChange={handleSwitcedEmailChange} />}
          />
          <TextField
            id="address-multiline"
            label="Alamat Perusahaan"
            fullWidth
            multiline
            value={address}
            onChange={handleAddressChange}
          />
          <FormControl
            fullWidth
            error={formError && !companyTypes.includes(selectedCompanyType)}
            sx={{ marginY: '0.5em' }}
          >
            <InputLabel id="select-company-type-label">
              Pilih Tipe Perusahaan:
            </InputLabel>
            <Select
              labelId="select-company-type-label"
              id="company-type-selected"
              value={selectedCompanyType}
              onChange={handleCompanyTypeChange}
            >
              {companyTypes.map((companyType, index) => (
                <MenuItem key={index} value={companyType}>
                  {companyType}
                </MenuItem>
              ))}
            </Select>
            {formError && !companyTypes.includes(selectedCompanyType) && (
              <Typography variant="caption" color="error">
                Pilih salah satu tipe perusahaan
              </Typography>
            )}
         

 </FormControl>
          <TextField
            margin="dense"
            id="npwp"
            label="NPWP Perusahaan"
            fullWidth
            type="text"
            variant="standard"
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

## Code Structure:

The `DialogAddBook` component is a dialog form for adding a new book. It takes two props:

1. `addDialogState` (boolean): Determines whether the dialog is open or closed.
2. `handleClose` (function): Callback function to handle the close event of the dialog.

The component uses several MUI components, such as `Button`, `TextField`, `Dialog`, `DialogContent`, `DialogContentText`, `DialogTitle`, `Typography`, `FormControl`, `FormControlLabel`, `InputLabel`, `MenuItem`, `Switch`, and `Select`.

The component maintains state using the `useState` hook for various form fields and form validation. The form fields include `email`, `name`, `address`, `npwp`, `switchBookEmail`, `emailFieldEnabled`, `formError`, and `selectedCompanyType`.

The component provides the following functionalities:

1. Input validation: The component includes a `validateEmail` function that uses a regular expression to validate the email format. The `validateForm` function validates the form fields based on specific conditions.
2. Event handlers: The component includes event handlers for field changes, such as `handleNameChange`, `handleCompanyTypeChange`, `handleAddressChange`, `handleNpwpChange`, `handleSwitcedEmailChange`, and `handleEmailChange`.
3. Form submission: The `handleSubmit` function is called when the form is submitted. It performs form validation and logs the form data if valid.
4. Dialog actions: The component includes cancel and submit buttons in the `DialogActions` component. The cancel button calls the `resetAddBookForm` function, which resets the form fields and closes the dialog.
