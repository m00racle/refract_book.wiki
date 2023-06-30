This part focus more on the design basics of the Book UI. 

## Use Case
Use case will define what users might do when they got to the specific book page.

<img src="images/use_case_book_ui.jpg" alt="use case diagram for book UI" />

The use case suggest:
1. after accessing the book page the user can choose to :
- Modify the book settings
- Add transaction directly
- Add/Edit document related to transaction.

2. All transactions or document involving cash payments or incomes must declared the type of cash flow it represent 
3. The edit of document or add then straight directly to transaction submit.


I know that validaton is not yet included in the use case but this is system not user action.

I still have the same Navigation Bar as 

<img src="images/navbar.jpg" alt="navigation bar" />

The navigation bar has drawer in the left corner, since there are many use case happening in the book page the drawer is the perfect place to put the functionalities.

## (WRONG) Example for Nav Bar Drawer

If you have a file structure like `/pages/user/[userId].js`, it means that you have a dynamic route parameter `userId` in the URL. In this case, when the user clicks on "Inbox" in the drawer and you want to change the component rendered to `<Inbox />` and update the URL to `/user/{userId}/inbox`, you can use the following approach:

1. Create a new file `inbox.js` inside the `/pages/user` directory. This file will contain the `<Inbox />` component code.
2. In the `inbox.js` file, you can access the `userId` from the dynamic route using `useRouter` hook provided by Next.js.
3. Update the `onClick` event handler for the "Inbox" item in the drawer to navigate to the desired URL using `router.push`:

If you want to navigate to the `/user/{userId}/inbox` page from the `/user/[userId].js` page and include the navigation bar on the `inbox.js` page, you can follow these steps:

1. Create the `inbox.js` page component in the `/pages/user` directory. This component should include the navigation bar and the inbox content.

```jsx
import NavigationBar from '../../components/NavigationBar';
import Inbox from '../../components/Inbox';

export default function InboxPage() {
  return (
    <>
      <NavigationBar />
      <Inbox />
    </>
  );
}
```

2. In the `[userId].js` page component, use `router.push` to navigate to the `/user/{userId}/inbox` route.

```jsx
import { useRouter } from 'next/router';

export default function UserPage() {
  const router = useRouter();
  const { userId } = router.query;

  const handleInboxClick = () => {
    router.push(`/user/${userId}/inbox`);
  };

  return (
    <>
      <NavigationBar />
      <h1>User Page</h1>
      <button onClick={handleInboxClick}>Go to Inbox</button>
    </>
  );
}
```

When the button is clicked, it will trigger the `handleInboxClick` function, which uses `router.push` to navigate to the `/user/{userId}/inbox` route. The `inbox.js` page component will be rendered with the navigation bar included.

Make sure to adjust the file paths and component names based on your project structure and component naming conventions.

WARNING: up to this place the whole URL naming system in this part is WRONG! Next is the Correction for this issue.

## CORRECTION: Drawer Router Push
To be clear the WRONG part from the section above ((WRONG) Example for Nav Bar Drawer which going forward will be identified as PREVIOUS SECTION) is only on the `router.push(URL)` section. Other part that interact with the menu drawer is so far legit. 

### The mistake
So let's begin with highlighting the problem. In the PREVIOUS SECTION we want to build new page around this URL: "/user/${userId}/inbox" which means that indicates specific inbox for specific user id. The user id is an dynamic part of the URL which value varies according to the user login to the apps. 

So the PREVIOUS SECTION told that in order to achieve this it required to build new file `/pages/user/inbox.js` which means this will be in the same directory as the `/pages/user/[userId].js` file. Note the [userId] means it has dynamic value in Next.js.

However, when you do this and code as in the PREVIOUS SECTION example by using `route.push("/user/${userId}/inbox")` you will get 404 Error because that page does not exist.

### Solution 
In this solution I use real world example that is different from the inbox case above. We use the case of the Bookmaker app where I want to create transaction page for each specific book. Meaning it will have URI address: `/book/${bookId}/transaction`. In order to achieve this I need to prepare a page called `transaction.js` but HERE IS THE MAIN DIFFERENT the location must be:

<img width="315" alt="directory structure" src="https://github.com/m00racle/refract_book/assets/33504187/afe41951-ee26-48f7-963b-a9e447f3799e">

As you can see in the image above the directory structure involving the folder named `[userId]` and inside it we put the `transaction.js` file. The principle remains the same when naming a folder enclosed in [ ] it means that the naming is using dynamic value. Thus when using this function in `/components/BookNavBar.js`:

```jsx
const handlePush = (target) => {
        // handle push target
        router.push(`/book/${bookId}/${target}`);
        handleCloseNavMenu();
    }
```

if the user click the specific menu button it will be read as `target` parameter then using String literal `${target}` it can be incorporated into the URL argument for the router.push() function.

### WARNING: router query
Look at this code inside `/pages/book/[bookId]/transaction.js`:

```jsx
export default function TransactionPage() {
    const router = useRouter();
    const { bookId } = router.query;
    console.log("router query: ", router.query);
    const formattedBookId = bookId ? bookId.toString() : '';
    // const formattedTarget = target ? target.toString() : '';
```

see the commented out line which involving trying to define a target variable. If you look closely when calling the URL to this page we use this function: 

```jsx
router.push(`/book/${bookId}/${target}`);
```

Then PREVIOUSLY I think since I also use target variable as dynamic value IN THE FUNCTION it will also be registered in :

```jsx
const { bookId } = router.query;
```

part of the code. Fortunately, when I use `console.log` to inspect the content of the router query it consist of:

```js
{"bookId":"2"}
```

since at the moment I chose to open the book with id of 2. 

What does this means? Well it means `router.query` only consist of dynamic placeholders in the /pages directory structure. The `bookId` is one because its name is used for one dynamic js file and one dynamic folder names. Meanwhile `target` is only a variable inside js file, thus it does not included inside the router.query. 

This will helps a lot to carry over identification of data that will be displayed inside the page. Thus always make sure to use id (unique key) to represent the [bookId] dynamic naming in which will be carried over by the router.query object.

### Warning about router.push(URL) in Next.js
Yes, that's correct. In Next.js, the `router.push` function takes a URL as an argument that is relative to the `pages` directory. The URL should be specified without the `/pages` prefix.

For example, if you have a page component located at `/pages/user/inbox.js`, you can navigate to it using `router.push('/user/inbox')`.

This relative URL approach allows Next.js to handle client-side routing and render the appropriate page component based on the URL. It abstracts away the actual file system structure and provides a clean way to define routes and navigate between pages in your application.

## Only Re-render Component
This is not applicable for our navigator bar drawer but this can be implemented later when we want to add additional form whenever user choose transaction in cash:
```jsx
import React, { useState } from 'react';
import { useRouter } from 'next/router';
import { AppBar, Toolbar, IconButton, Typography, Drawer, List, ListItem, ListItemIcon, ListItemText } from '@mui/material';
import MenuIcon from '@mui/icons-material/Menu';
import InboxIcon from '@mui/icons-material/MoveToInbox';
import MailIcon from '@mui/icons-material/Mail';
import Inbox from './Inbox';
import Mail from './Mail';

const NavigationBar = () => {
  const router = useRouter();
  const [openDrawer, setOpenDrawer] = useState(false);
  const [selectedMenu, setSelectedMenu] = useState('inbox');

  const toggleDrawer = () => {
    setOpenDrawer(!openDrawer);
  };

  const handleMenuClick = (menu, path) => {
    setSelectedMenu(menu);
    toggleDrawer();
    router.push(path);
  };

  const renderView = () => {
    switch (selectedMenu) {
      case 'inbox':
        return <Inbox />;
      case 'mail':
        return <Mail />;
      default:
        return null;
    }
  };

  return (
    <>
      <AppBar position="static">
        <Toolbar>
          <IconButton edge="start" color="inherit" aria-label="menu" onClick={toggleDrawer}>
            <MenuIcon />
          </IconButton>
          <Typography variant="h6" component="div" sx={{ flexGrow: 1 }}>
            My App
          </Typography>
        </Toolbar>
      </AppBar>
      <Drawer anchor="left" open={openDrawer} onClose={toggleDrawer}>
        <List>
          <ListItem button onClick={() => handleMenuClick('inbox', '/user/inbox')}>
            <ListItemIcon>
              <InboxIcon />
            </ListItemIcon>
            <ListItemText primary="Inbox" />
          </ListItem>
          <ListItem button onClick={() => handleMenuClick('mail', '/user/mail')}>
            <ListItemIcon>
              <MailIcon />
            </ListItemIcon>
            <ListItemText primary="Mail" />
          </ListItem>
        </List>
      </Drawer>
      {renderView()}
    </>
  );
};

export default NavigationBar;
```