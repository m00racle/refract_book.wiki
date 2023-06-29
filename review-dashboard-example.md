# REVIEW: Codelab Dashboard using Next.js and Firebase
Here is the code 



## Code Review
Sure! Let's go through the logic and line-by-line syntax of the code you provided:

1. The code starts by importing various modules and components from Next.js, Material-UI (MUI), and custom components.
```javascript
import { useState, useEffect } from 'react';
import Head from 'next/head';
import { useRouter } from 'next/router';
import { Alert, Button, CircularProgress, Container, Dialog, DialogContent, DialogActions, Divider, IconButton, Snackbar, Stack, Typography } from '@mui/material';
import AddIcon from '@mui/icons-material/Add';
import NavBar from '../components/navbar';
import ReceiptRow from '../components/receiptRow';
import ExpenseDialog from '../components/expenseDialog';
import { useAuth } from '../firebase/auth';
import { deleteReceipt, getReceipts } from '../firebase/firestore';
import { deleteImage } from '../firebase/storage';
import styles from '../styles/dashboard.module.scss';
```

2. Constants like success and error messages are defined using the `RECEIPTS_ENUM` object, which represents different states of receipts.
```js
// Enum to represent different states of receipts
export const RECEIPTS_ENUM = Object.freeze({
  none: 0,
  add: 1,
  edit: 2,
  delete: 3,
});
```
-> see the Deeper look: Enum below
There are not so much explanation about the map here:
```js
const SUCCESS_MAP = {
  [RECEIPTS_ENUM.add]: ADD_SUCCESS,
  [RECEIPTS_ENUM.edit]: EDIT_SUCCESS,
  [RECEIPTS_ENUM.delete]: DELETE_SUCCESS
}

const ERROR_MAP = {
  [RECEIPTS_ENUM.add]: ADD_ERROR,
  [RECEIPTS_ENUM.edit]: EDIT_ERROR,
  [RECEIPTS_ENUM.delete]: DELETE_ERROR
}
```
-> see the Deeper look: Maps below

3. The `Dashboard` component is exported as the default component.

4. Inside the `Dashboard` component, hooks like `useState` and `useEffect` are imported from React.

5. The `useAuth` hook is imported from the custom `useAuth` module, which is responsible for handling Firebase authentication.

6. The `useRouter` hook is imported from Next.js to access the router object.

7. Several state variables are declared using the `useState` hook, such as `action`, `isLoadingReceipts`, `deleteReceiptId`, `deleteReceiptImageBucket`, `receipts`, `updateReceipt`, `snackbarMessage`, `showSuccessSnackbar`, and `showErrorSnackbar`.

8. The `useEffect` hook is used to redirect the user to the homepage if they are not authenticated (`isLoading` and `authUser`).

9. Another `useEffect` hook is used to fetch receipts when the `authUser` changes. It calls the `getReceipts` function from Firebase, passing the user ID and appropriate state setters as arguments. The returned value is a cleanup function that unsubscribes from the database snapshot.

10. The `onResult` function is defined to set the appropriate snackbar message based on the result of an operation (`receiptEnum` and `isSuccess`). It sets the `snackbarMessage` state variable accordingly and shows either the success or error snackbar.

11. Several helper functions are defined, such as `onClickAdd`, `onUpdate`, `onClickDelete`, `resetDelete`, and `onDelete`. These functions update the `action`, `updateReceipt`, `deleteReceiptId`, and `deleteReceiptImageBucket` state variables.

12. The `onDelete` function is responsible for deleting a receipt from the database and associated image from Firebase Storage. It uses the `deleteReceipt` and `deleteImage` functions from Firebase. After deleting, it calls `resetDelete` and `onResult` to handle the result of the delete operation.

13. The JSX code renders the UI components conditionally based on the authentication status and receipt loading state.

14. The `CircularProgress` component from MUI is shown if the user is not authenticated or if receipts are still loading.

15. When the user is authenticated and receipts are loaded, the actual dashboard UI is rendered.

16. The `NavBar` component is displayed.

17. The `Container` component from MUI is used as a wrapper for the main content.

18. Two `Snackbar` components are used to display success and error messages. They are conditionally shown based on the `showSuccessSnackbar` and `showErrorSnackbar` state variables.

19. The `Stack` component from MUI is used to display the title and an "Add" button.

20. The `Typography` component is used to display the title "EXPENSES".

21. The `IconButton` component from MUI is used to display the "Add" button with an icon.

22. The `receipts` array is mapped over to render individual `ReceiptRow` components. Each receipt row represents a single receipt and displays options for editing and deleting.

23. The `ReceiptRow` component is imported from the specified file and is rendered for each receipt in the `receipts` array.

24. The `ExpenseDialog` component is conditionally rendered when the `action` is either "add" or "edit". It

 is responsible for adding or editing a receipt.

25. The `Dialog` component from MUI is conditionally rendered when the `action` is "delete". It displays a confirmation dialog for deleting a receipt.

That covers the logic and line-by-line syntax of the code you provided. Let me know if you have any specific questions or if there's anything else you'd like me to explain!\

## Deeper look: Enum
In JavaScript, an enumeration (enum) is a way to define a set of named values that represent a set of possible states or options. However, JavaScript doesn't have built-in support for enums like some other programming languages. Instead, developers often use objects or constants to achieve similar functionality.

In the code you provided, an enum-like structure is created using an object to represent different states of receipts. Here's a breakdown of the usage:
```js
// Enum to represent different states of receipts
export const RECEIPTS_ENUM = Object.freeze({
  none: 0,
  add: 1,
  edit: 2,
  delete: 3,
});
```

1. `RECEIPTS_ENUM` is defined as a constant using `const`.
```js
export const RECEIPTS_ENUM
```
2. `Object.freeze()` is used to make the object immutable, preventing any modifications to its properties.
```js
 Object.freeze({...});
```

3. Inside the object, each property represents a **state** of a receipt, such as "none," "add," "edit," and "delete."
4. The property names are the state names, and the corresponding values are numeric identifiers assigned to each state. In this case, the identifiers are simple integers starting from 0 and incrementing by 1 for each state.
5. By using an object, you can associate meaningful names with the state identifiers, which can make the code more readable and maintainable.

In the code, **this enum-like structure is used to define success and error messages associated with each state of receipts**. The `SUCCESS_MAP` and `ERROR_MAP` objects **map the state identifiers (enum values) to the corresponding success and error messages**.

For example, `RECEIPTS_ENUM.add` refers to the identifier (1) associated with the "add" state. By using this enum-like structure, you can easily retrieve the associated success or error message for a specific state using the `SUCCESS_MAP` or `ERROR_MAP`.

Overall, the enum-like structure in the code provides a way to represent and identify different states of receipts in a more readable and centralized manner, making it easier to handle and manage these states throughout the codebase.

## Deeeper look: Maps
In JavaScript, the `map` function is an array method that allows you to iterate over each element of an array and apply a transformation or mapping function to each element, creating a new array with the transformed values.

However, in the code snippet you provided, the term "map" is used in a different context. It refers to the mapping of values from one object to another, rather than the `Array.prototype.map` method.

In the code snippet, there are two objects defined: `SUCCESS_MAP` and `ERROR_MAP`. These objects are essentially key-value pairs, where the keys are properties from the `RECEIPTS_ENUM` object, and the values are the corresponding success and error messages.

```js
const SUCCESS_MAP = {
  [RECEIPTS_ENUM.add]: ADD_SUCCESS,
  [RECEIPTS_ENUM.edit]: EDIT_SUCCESS,
  [RECEIPTS_ENUM.delete]: DELETE_SUCCESS
}

const ERROR_MAP = {
  [RECEIPTS_ENUM.add]: ADD_ERROR,
  [RECEIPTS_ENUM.edit]: EDIT_ERROR,
  [RECEIPTS_ENUM.delete]: DELETE_ERROR
}
```

Here's a breakdown of how this mapping works:

1. `SUCCESS_MAP` and `ERROR_MAP` are objects defined using the object literal syntax (`{}`).
2. The keys of both objects are enclosed in square brackets (`[]`), which allows for dynamic property names using the values from the `RECEIPTS_ENUM` object.
3. Each key is an identifier from the `RECEIPTS_ENUM` object, such as `RECEIPTS_ENUM.add`, `RECEIPTS_ENUM.edit`, and `RECEIPTS_ENUM.delete`.
4. The values assigned to these keys are the corresponding success or error messages, such as `ADD_SUCCESS`, `EDIT_SUCCESS`, `DELETE_SUCCESS`, `ADD_ERROR`, `EDIT_ERROR`, and `DELETE_ERROR`.

By using this mapping, you can easily retrieve the appropriate success or error message based on the state of a receipt. For example, if you have the value `RECEIPTS_ENUM.edit`, you can access the corresponding success message by using `SUCCESS_MAP[RECEIPTS_ENUM.edit]`, which would give you the value `EDIT_SUCCESS`.

Overall, this mapping allows for a centralized and convenient way to associate success and error messages with the different states of receipts defined in the `RECEIPTS_ENUM` object.

## States of the process
Building a state diagram is an excellent approach to understanding the process and flow of states in your code. It can help visualize the transitions between different states and how the code handles them. Here's an example state diagram based on the code you provided:

```
    +------------------+
    |     isLoading    |
    +------------------+
           |
           |
   +-------v--------+
   |    authUser    |
   +-------+--------+
           |
           |
   +-------v--------+
   |isLoadingReceipts|
   +-------+--------+
           |
           |
   +-------v--------+
   |    receipts    |
   +-------+--------+
           |
           |
   +-------v--------+
   |     action     |
   +-------+--------+
           |
           |
   +-------v--------+
   |snackbarMessage |
   +-------+--------+
           |
           |
  +--------v-------+
  | showSuccessSnackbar |
  +--------+-------+
           |
           |
  +--------v-------+
  | showErrorSnackbar |
  +--------+-------+
           |
           |
  +--------v-------+
  |       Router      |
  +--------+-------+
           |
           |
  +--------v-------+
  |  ExpenseDialog  |
  +--------+-------+
           |
           |
  +--------v-------+
  |     Dialog       |
  +--------+-------+
           |
           |
  +--------v-------+
  |  ReceiptRow    |
  +----------------+
```

This state diagram represents the different states and their relationships in the code. Here's a brief explanation of the states:

- `isLoading`: Represents whether the application is currently loading.
- `authUser`: Represents the authenticated user. If `null`, the user is not authenticated.
- `isLoadingReceipts`: Indicates whether receipts are being loaded.
- `receipts`: Represents the array of receipts.
- `action`: Represents the current action being performed, such as adding, editing, or deleting a receipt.
- `snackbarMessage`: Stores the message to be displayed in the snackbar.
- `showSuccessSnackbar`: Indicates whether the success snackbar should be shown.
- `showErrorSnackbar`: Indicates whether the error snackbar should be shown.
- `Router`: Represents the Next.js router.
- `ExpenseDialog`: Represents the dialog for adding or editing an expense.
- `Dialog`: Represents the delete confirmation dialog.
- `ReceiptRow`: Represents a single row in the receipt list.

The arrows between states represent the flow of information or transitions between states.

Note that this state diagram is a simplified representation based on the code snippet you provided. The actual state diagram for your application may include additional states and transitions depending on the complete codebase and the interactions between components.

By referring to this state diagram, you can visualize the state flow and better understand how the different components and states interact in your code.

### Using UML?
Yes, UML (Unified Modeling Language) does have a specific diagram called the State Machine Diagram, which is commonly used to depict the process and flow of states in a system. The State Machine Diagram is a part of the behavioral diagrams in UML and is particularly useful for modeling complex systems with multiple states and state transitions.

In a State Machine Diagram, you can represent states as nodes (rectangles) and state transitions as directed arcs (arrows) between the nodes. Additionally, you can include events, actions, and conditions associated with state transitions.

Here's a simplified example of how the State Machine Diagram could represent the process in your code:

```
+-------------------+
|     isLoading     |
+--------+----------+
         |
         |
         | isAuthenticated
         |
+--------v----------+
|     authUser       |
+--------+----------+
         |
         |
+--------v----------+
|isLoadingReceipts  |
+--------+----------+
         |
         |
+--------v----------+
|      receipts     |
+--------+----------+
         |
         |
+--------v----------+
|       action       |
+--------+----------+
         |
         |
         | add/edit/delete
         |
+--------v----------+
|     Snackbar      |
+--------+----------+
         |
         |
         | show/hide success or error snackbar
         |
+--------v----------+
|     Router        |
+--------+----------+
         |
         |
+--------v----------+
| ExpenseDialog     |
+--------+----------+
         |
         |
+--------v----------+
|     Dialog         |
+--------+----------+
         |
         |
+--------v----------+
|    ReceiptRow      |
+-------------------+
```

In this State Machine Diagram:

- Each node represents a state.
- The directed arcs represent state transitions triggered by specific events or conditions.
- The `isAuthenticated`, `add/edit/delete`, and `show/hide success or error snackbar` are examples of events or conditions that trigger state transitions.
- The `Snackbar`, `Router`, `ExpenseDialog`, `Dialog`, and `ReceiptRow` are components or entities associated with specific states.

The State Machine Diagram provides a high-level overview of the state transitions and the flow of the process in your code. It can help visualize how different components and states interact and provide a clearer understanding of the overall system behavior.

Note that this is a simplified representation, and depending on the complexity of your application, the State Machine Diagram might include additional states, transitions, and conditions.

Using a tool or diagramming software that supports UML, you can create a more detailed State Machine Diagram specific to your codebase by including additional states, transitions, and conditions based on the complete set of states and interactions in your system.

## Full Code
```javascript
import { useState, useEffect } from 'react';
import Head from 'next/head';
import { useRouter } from 'next/router';
import { Alert, Button, CircularProgress, Container, Dialog, DialogContent, DialogActions, Divider, IconButton, Snackbar, Stack, Typography } from '@mui/material';
import AddIcon from '@mui/icons-material/Add';
import NavBar from '../components/navbar';
import ReceiptRow from '../components/receiptRow';
import ExpenseDialog from '../components/expenseDialog';
import { useAuth } from '../firebase/auth';
import { deleteReceipt, getReceipts } from '../firebase/firestore';
import { deleteImage } from '../firebase/storage';
import styles from '../styles/dashboard.module.scss';

const ADD_SUCCESS = "Receipt was successfully added!";
const ADD_ERROR = "Receipt was not successfully added!";
const EDIT_SUCCESS = "Receipt was successfully updated!";
const EDIT_ERROR = "Receipt was not successfully updated!";
const DELETE_SUCCESS = "Receipt successfully deleted!";
const DELETE_ERROR = "Receipt not successfully deleted!";

// Enum to represent different states of receipts
export const RECEIPTS_ENUM = Object.freeze({
  none: 0,
  add: 1,
  edit: 2,
  delete: 3,
});

const SUCCESS_MAP = {
  [RECEIPTS_ENUM.add]: ADD_SUCCESS,
  [RECEIPTS_ENUM.edit]: EDIT_SUCCESS,
  [RECEIPTS_ENUM.delete]: DELETE_SUCCESS
}

const ERROR_MAP = {
  [RECEIPTS_ENUM.add]: ADD_ERROR,
  [RECEIPTS_ENUM.edit]: EDIT_ERROR,
  [RECEIPTS_ENUM.delete]: DELETE_ERROR
}

export default function Dashboard() {
  const { authUser, isLoading } = useAuth();
  const router = useRouter();
  const [action, setAction] = useState(RECEIPTS_ENUM.none);
  
  // State involved in loading, setting, deleting, and updating receipts
  const [isLoadingReceipts, setIsLoadingReceipts] = useState(true);
  const [deleteReceiptId, setDeleteReceiptId] = useState("");
  const [deleteReceiptImageBucket, setDeleteReceiptImageBucket] = useState("");
  const [receipts, setReceipts] = useState([]);
  const [updateReceipt, setUpdateReceipt] = useState({});

  // State involved in snackbar
  const [snackbarMessage, setSnackbarMessage] = useState("");
  const [showSuccessSnackbar, setSuccessSnackbar] = useState(false);
  const [showErrorSnackbar, setErrorSnackbar] = useState(false);

  // Listen for changes to loading and authUser, redirect if needed
  useEffect(() => {
    if (!isLoading && !authUser) {
      router.push('/');
    }
  }, [authUser, isLoading])

  // Get receipts once user is logged in
  useEffect(async () => {
    if (authUser) {
      const unsubscribe = await getReceipts(authUser.uid, setReceipts, setIsLoadingReceipts);
      return () => unsubscribe();
    }
  }, [authUser])

  // Sets appropriate snackbar message on whether @isSuccess and updates shown receipts if necessary
  const onResult = async (receiptEnum, isSuccess) => {
    setSnackbarMessage(isSuccess ? SUCCESS_MAP[receiptEnum] : ERROR_MAP[receiptEnum]);
    isSuccess ? setSuccessSnackbar(true) : setErrorSnackbar(true);
    setAction(RECEIPTS_ENUM.none);
  }

  // For all of the onClick functions, update the action and fields for updating

  const onClickAdd = () => {
    setAction(RECEIPTS_ENUM.add);
    setUpdateReceipt({});
  }

  const onUpdate = (receipt) => {
    setAction(RECEIPTS_ENUM.edit);
    setUpdateReceipt(receipt);
  }

  const onClickDelete = (id, imageBucket) => {
    setAction(RECEIPTS_ENUM.delete);
    setDeleteReceiptId(id);
    setDeleteReceiptImageBucket(imageBucket);
  }

  const resetDelete = () => {
    setAction(RECEIPTS_ENUM.none);
    setDeleteReceiptId("");
  }

  // Delete receipt image from Storage
  const onDelete = async () => {
    let isSucceed = true;
    try {
      await deleteReceipt(deleteReceiptId);
      await deleteImage(deleteReceiptImageBucket);
    } catch (error) {
      isSucceed = false;
    }
    resetDelete();
    onResult(RECEIPTS_ENUM.delete, isSucceed);
  }

  return ((!authUser || isLoadingReceipts) ?
    <CircularProgress color="inherit" sx={{ marginLeft: '50%', marginTop: '25%' }}/>
    :
    <div>
      <Head>
        <title>Expense Tracker</title>
      </Head>

      <NavBar />
      <Container>
        <Snackbar open={showSuccessSnackbar} autoHideDuration={1500} onClose={() => setSuccessSnackbar(false)}
                  anchorOrigin={{ horizontal: 'center', vertical: 'top' }}>
          <Alert onClose={() => setSuccessSnackbar(false)} severity="success">{snackbarMessage}</Alert>
        </Snackbar>
        <Snackbar open={showErrorSnackbar} autoHideDuration={1500} onClose={() => setErrorSnackbar(false)}
                  anchorOrigin={{ horizontal: 'center', vertical: 'top' }}>
          <Alert onClose={() => setErrorSnackbar(false)} severity="error">{snackbarMessage}</Alert>
        </Snackbar>
        <Stack direction="row" sx={{ paddingTop: "1.5em" }}>
          <Typography variant="h4" sx={{ lineHeight: 2, paddingRight: "0.5em" }}>
            EXPENSES
          </Typography>
          <IconButton aria-label="edit" color="secondary" onClick={onClickAdd} className={styles.addButton}>
            <AddIcon />
          </IconButton>
        </Stack>
        { receipts.map((receipt) => (
          <div key={receipt.id}>
            <Divider light />
            <ReceiptRow receipt={receipt}
                        onEdit={() => onUpdate(receipt)}
                        onDelete={() => onClickDelete(receipt.id, receipt.imageBucket)} />
          </div>)
        )}
      </Container>
      <ExpenseDialog edit={updateReceipt}
                     showDialog={action === RECEIPTS_ENUM.add || action === RECEIPTS_ENUM.edit}
                     onError={(receiptEnum) => onResult(receiptEnum, false)}
                     onSuccess={(receiptEnum) => onResult(receiptEnum, true)}
                     onCloseDialog={() => setAction(RECEIPTS_ENUM.none)}>
      </ExpenseDialog>
      <Dialog open={action === RECEIPTS_ENUM.delete} onClose={resetDelete}>
        <Typography variant="h4" className={styles.title}>DELETE EXPENSE</Typography>
        <DialogContent>
            <Alert severity="error">This will permanently delete your receipt!</Alert>
        </DialogContent>
        <DialogActions sx={{ padding: '0 24px 24px'}}>
          <Button color="secondary" variant="outlined" onClick={resetDelete}>
              Cancel
          </Button>
          <Button color="secondary" variant="contained" onClick={onDelete} autoFocus>
              Delete
          </Button>
        </DialogActions>
      </Dialog>
    </div>
  )
}
```