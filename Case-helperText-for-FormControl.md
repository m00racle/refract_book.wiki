## CASE: Material UI FormControl component can't use helperText prop
The premise of this case is inside the `component/DialogAddBook.js` file.

## Brief Problem
I can't use helperText prop in the <FormControl/> componenet with <Select/> component while it can use error prop. Does the Form Control can't have helperText prop? Where can I put the helperText then?

## Answer
You are correct, I apologize for the confusion. The `FormControl` component in Material-UI does not have a `helperText` prop. The `helperText` prop is specific to certain form components like `TextField`. 

To provide helper text or error messages for the `Select` component within the `FormControl`, you can use alternative approaches:

1. Place the helper text below the `FormControl` component:
```jsx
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
{formError && !companyTypes.includes(selectedCompanyType) && (
    <Typography variant="caption" color="error">
        Invalid company type selected.
    </Typography>
)}
```

2. Wrap the `FormControl` and `Select` component in a separate component and include the helper text within that component:
```jsx
const SelectWithHelperText = () => (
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
        {formError && !companyTypes.includes(selectedCompanyType) && (
            <Typography variant="caption" color="error">
                Invalid company type selected.
            </Typography>
        )}
    </FormControl>
);

// Usage within the main component
<SelectWithHelperText />
```

Both of these approaches allow you to display helper text or error messages alongside the `Select` component within the `FormControl`. Choose the approach that best fits your desired layout and style.

## Solution (Closed)
I chooose the option where the Error message is located betweenthe </Select> amd </FormControl> tags.

```jsx
 <FormControl 
                        fullWidth
                        error={formError && !companyTypes.includes(selectedCompanyType)}
                        // WARNING: this form control can't have helperText so I omit it
                        sx={{marginY: "0.5em"}}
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
                        {formError && !companyTypes.includes(selectedCompanyType) && (
                            <Typography variant="caption" color="error">
                                Pilih salah satu tipe perusahaan
                            </Typography>
                        )}
                    </FormControl>
```
I think this is the most appropriate solution since it still denotes that the error message is part of the Select form control.

This solution is already tested for both submit and cancel button clicks. Also for scenario where the user cloe the dialog box.
Note that all tests done manually during the proving ground for this solution.