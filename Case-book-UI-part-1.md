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

## Example for Nav Bar Drawer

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