This case involving making tests for the Next.js code. 
The rcommended test platform is jest for Next.js with alternatives are mocha and Cypress.
Other alternatives like Testing Library are not being considered at the moment this document is made.

At the start it was only to test if the test library can cope with the test requirement. 
The process met many obstacles because the dependencies are 
This case is unique since involving the latest iteration of Next.js which out of scope of the Chat GPT AI. 
Thus the problem solving steps provided by the AI are luckluster to say the least.
That is why I think it is important to put this into the Case Study.

## Background
The objective to this issue is not to test the code per se. 
The focus is more on proving that test can be done for Next.js which will be important factor later on.
In this phase it was decided to make test for this page at /components/BookCard.js as proving ground:
```js
import Paper from '@mui/material/Paper';
import Grid from '@mui/material/Grid';
import { Box, Button, Dialog, DialogActions, DialogContent, DialogContentText, DialogTitle, Stack, Typography } from '@mui/material';
import ModeEditOutlineIcon from '@mui/icons-material/ModeEditOutline';
import DeleteForeverIcon from '@mui/icons-material/DeleteForever';
import Fab from '@mui/material/Fab';
import { useState } from 'react';
import { useRouter } from 'next/router';

export default function BookCard({ bookId, bookData, deleteFunc }) {
    const [openDeleteDialog, setOpenDeleteDialog] = useState(false);
    const router = useRouter();

    const handleEditClick = () => {
        router.push(`/book/${bookId}`);
    };

    const handleDeleteClick = () => {
        // handle when the delete FAB is clicked:
        setOpenDeleteDialog(true);
    };

    const handleDeleteDialogClose = () => {
        // handle when the delete dialog is cancelled or closed
        setOpenDeleteDialog(false);
    };

    const handleDeleteYesClick = () => {
        // handle when user click Yes sure button in delete dialog
        // TODO: change with the actual delete to the database
        console.log("delete the book");
        deleteFunc(bookId);
        
        // close the dialog
        handleDeleteDialogClose();
    };

    return (
        <Grid item xs={4}>
            <Paper elevation={3} >
                <Box display="flex" justifyContent="space-between">
                    <Typography variant='subtitle' component='h2' marginLeft={"1em"}>{bookData.name}</Typography>
                    <Stack direction="row" spacing={"0.5em"}>
                        
                        <Fab color='primary' aria-label='edit book' onClick={handleEditClick}><ModeEditOutlineIcon /></Fab>
                        
                        <Fab data-testid="delete-book-fab" color='secondary' aria-label='delete book' onClick={handleDeleteClick}><DeleteForeverIcon /></Fab>
                        {/* Dialog for delete book confirmation */}
                        <Dialog
                            open={openDeleteDialog}
                            onClose={handleDeleteDialogClose}
                            aria-labelledby='alert-delete-dialog-title'
                            aria-describedby='alert-delete-dialog-description'
                        >
                            <DialogTitle id="alert-delete-dialog-title" data-testid="alert-delete-dialog-title" >
                                {/* TODO: insert string literal of the Book name or id */}
                                {"Delete the book?"}
                            </DialogTitle>
                            <DialogContent>
                                <DialogContentText id="alert-delete-dialog-description" data-testid="alert-delete-dialog-description" >
                                    This action is irreversible, Once the book is deleted you cannot restore it.
                                </DialogContentText>
                            </DialogContent>
                            <DialogActions>
                                <Button onClick={handleDeleteDialogClose}>Cancel</Button>
                                <Button onClick={handleDeleteYesClick}>Yes, delete</Button>
                            </DialogActions>
                        </Dialog>

                    </Stack>
                </Box>
            </Paper>
        </Grid>
    );
}
```
The recommended test platform for Next.js are Jest and mocha since I want to add the test expansion to the integration with the Firebase emulator.

Thus this Case study will revolving around implementig the test platform from setup, implementation up to the consequences on selecting testing platform.

## Choosing Testing Platform
The final comparison is down to Jest and Mocha. Jest is a clear choice since it is the recommended testing library by default on Next.js. 
However, there are more than that statement why mocha was abandoned in the end.

In order to use mocha we need to install these dependencies:
- mocha
- chai 
- enzyme

for some reason the `enzyme` library is red flagged as deprecated which makes the npm unable to resolve dependency tree.
```bash
npm WARN idealTree Removing dependencies.react in favor of devDependencies.react
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
npm ERR!
npm ERR! While resolving: refract_book@1.0.0
npm ERR! Found: react@16.14.0
npm ERR! node_modules/react
npm ERR! dev react@"" from the root project
npm ERR! peer react@"^16.0.0-0" from enzyme-adapter-react-16@1.15.7
npm ERR! node_modules/enzyme-adapter-react-16
npm ERR! dev enzyme-adapter-react-16@"" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! peer react@"^18.2.0" from react-dom@18.2.0
npm ERR! node_modules/react-dom
npm ERR! react-dom@"^18.2.0" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
```
The option to use `--force` and `--legacy-peer-deps` flags was also tested but when later on integrated to babel library it invoked similar error on and on. 
Therefore, it is decided to ditch mocha and choose jest.

Unlike mocha, jest dependencies installation happen seamlessly. 
However, the problem is just starting here.

## Babel vs Next.js
The test code to test the `/components/BookCard.js` located in `/_ _tests_ _/BookCard.test.js`. 
The pattern of test code located inside a directory name `_ _test_ _` forlder and the name ended with `.test.js` for JavaScript and `.test.ts` for TypeScript are standard practice for Jest as will be explained later;
Here is the test code:
```js
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { useRouter } from 'next/router';
import BookCard from '../components/BookCard';
import '@testing-library/jest-dom/extend-expect';

jest.mock('next/router', () => ({
  useRouter: jest.fn(),
}));

describe('BookCard component', () => {
  it('renders the book name correctly', () => {
    const bookId = 1;
    const bookData = { name: 'Sample Book' };
    const deleteFunc = jest.fn(); // Mock the delete function

    useRouter.mockImplementation(() => ({
      push: jest.fn(),
    }));

    render(<BookCard bookId={bookId} bookData={bookData} deleteFunc={deleteFunc} />);
    
    const bookName = screen.getByText('Sample Book');
    expect(bookName).toBeInTheDocument();
  });

  it('opens the delete confirmation dialog when delete button is clicked', () => {
    const bookId = 1;
    const bookData = { name: 'Sample Book' };
    const deleteFunc = jest.fn(); // Mock the delete function

    useRouter.mockImplementation(() => ({
      push: jest.fn(),
    }));

    render(<BookCard bookId={bookId} bookData={bookData} deleteFunc={deleteFunc} />);
    
    const deleteButton = screen.getByTestId('delete-book-fab');
    fireEvent.click(deleteButton);

    const dialogTitle = screen.getByTestId('alert-delete-dialog-title');
    const dialogContent = screen.getByTestId('alert-delete-dialog-content');

    expect(dialogTitle).toBeInTheDocument();
    expect(dialogContent).toBeInTheDocument();
  });

  // Other tests...
});
```
The highlight here is this two lines:
```js
    const dialogTitle = screen.getByTestId('alert-delete-dialog-title');
    const dialogContent = screen.getByTestId('alert-delete-dialog-content');
```
which detect element using prop called `data-testid` that needed because the jest can't use id to detect an element.

Now, the main problem is because the test involving few things:
- JSX elements
- Next.js library such as router
- usint ES6 version of JavaScript.

Thus, in order for this test to work the compiler need interpreter. This is where the `babel` libraries function needed. 

Here is [how to use babel in Jest for Next.js](https://github.com/m00racle/refract_book/issues/7#issuecomment-1619392267)

However, the problem is the use of `.babelrc` and/or `babel.config.js` will prevent the Next.js compiler to use SWC and prevent the use of Next/font meanwhile I can't remove any of them.

## Solution
Go to this [GitHub for next.js example with jest and babel](https://github.com/vercel/next.js/tree/canary/examples/with-jest-babel).
From the page are the example and settings on how to enable babel without using `.babelrc` and `babel.config.js`.

In this occassion I clean up my own dev dependecies and choose the dependencies mentioned in [package.json](https://github.com/vercel/next.js/blob/canary/examples/with-jest-babel/package.json):
```json
"devDependencies": {
    "@testing-library/jest-dom": "5.16.4",
    "@testing-library/react": "13.2.0",
    "@testing-library/user-event": "14.2.0",
    "@types/react": "18.0.9",
    "@types/testing-library__jest-dom": "5.14.5",
    "babel-jest": "28.1.0",
    "identity-obj-proxy": "3.0.0",
    "jest": "28.1.0",
    "jest-environment-jsdom": "28.1.0",
    "typescript": "4.6.4"
  }
```

Then just creates these files:
- [.eslintrc.json](https://github.com/vercel/next.js/blob/canary/examples/with-jest-babel/.eslintrc.json)
```json
{
  "root": true,
  "extends": ["next/core-web-vitals"],
  "plugins": ["testing-library"],
  "overrides": [
    // Only uses Testing Library lint rules in test files
    {
      "files": [
        "**/__tests__/**/*.[jt]s?(x)",
        "**/?(*.)+(spec|test).[jt]s?(x)"
      ],
      "extends": ["plugin:testing-library/react"]
    }
  ]
}
```
- [jest.config.js](https://github.com/vercel/next.js/blob/canary/examples/with-jest-babel/jest.config.js):
```js
// You can learn more about each option below in the Jest docs: https://jestjs.io/docs/configuration.

module.exports = {
  collectCoverageFrom: [
    '**/*.{js,jsx,ts,tsx}',
    '!**/*.d.ts',
    '!**/node_modules/**',
  ],
  moduleNameMapper: {
    // Handle CSS imports (with CSS modules)
    // https://jestjs.io/docs/webpack#mocking-css-modules
    '^.+\\.module\\.(css|sass|scss)$': 'identity-obj-proxy',

    // Handle CSS imports (without CSS modules)
    '^.+\\.(css|sass|scss)$': '<rootDir>/__mocks__/styleMock.js',

    // Handle image imports
    // https://jestjs.io/docs/webpack#handling-static-assets
    '^.+\\.(png|jpg|jpeg|gif|webp|avif|ico|bmp|svg)$': `<rootDir>/__mocks__/fileMock.js`,

    // Handle module aliases
    '^@/components/(.*)$': '<rootDir>/components/$1',

    '^@/pages/(.*)$': '<rootDir>/pages/$1',
  },
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testPathIgnorePatterns: ['<rootDir>/node_modules/', '<rootDir>/.next/'],
  transform: {
    // Use babel-jest to transpile tests with the next/babel preset
    // https://jestjs.io/docs/configuration#transform-objectstring-pathtotransformer--pathtotransformer-object
    '^.+\\.(js|jsx|ts|tsx)$': ['babel-jest', { presets: ['next/babel'] }],
  },
  transformIgnorePatterns: [
    '/node_modules/',
    '^.+\\.module\\.(css|sass|scss)$',
  ],
  testEnvironment: 'jest-environment-jsdom',
}
```
- [js.setup.js](https://github.com/vercel/next.js/blob/canary/examples/with-jest-babel/jest.setup.js):
```js
// Optional: configure or set up a testing framework before each test.
// If you delete this file, remove `setupFilesAfterEnv` from `jest.config.js`

// Used for __tests__/testing-library.js
// Learn more: https://github.com/testing-library/jest-dom
import '@testing-library/jest-dom/extend-expect'
```

For reference how to set the `jest.config.js` go to the [Configuring Jest web page](https://jestjs.io/docs/configuration)

### NOTE
Since the project uses JavaScript and NOT TypeScript thus other files in the [GitHub repo for with-jest-babel](https://github.com/vercel/next.js/tree/canary/examples/with-jest-babel) does not need to be copied.