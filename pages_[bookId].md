The `BookPage` component is a page that displays detailed information about a specific book. It fetches the book data from Firebase Firestore based on the provided `bookId`, and it requires the user to be authenticated. The component also allows the user to switch between different content views related to the book.

## Dependencies

- Next.js Router (`next/router`)
- Next.js Head (`next/head`)
- React Hooks (`react`, `useEffect`, `useState`)
- Material-UI Components (`@mui/material`)
- Firebase Auth Hook (`../../firebase/auth`)
- Firestore Book Functions (`../../firebase/firestore-book`)
- Custom Components (`../../components/BookNavBar`, `../../components/book/OverviewContent`, `../../components/book/TransactionContent`)

## Usage

```jsx
import BookPage from 'path/to/BookPage';

const MyBookPage = () => {
  return <BookPage />;
};
```

## Props

The `BookPage` component does not accept any props directly. Instead, it uses the following context hooks and components to fetch data and manage the state:

### Hooks

- `useAuth`: This hook is used to verify the user's authentication status and load the authenticated user data.

### Components

- `BookNavBar`: This component displays the navigation bar at the top of the page and allows the user to switch between different content views.

- `OverviewContent` and `TransactionContent`: These are custom components representing different content views related to the book. The `BookPage` component dynamically renders one of these components based on the selected `content`.

## Functionality

1. The component uses the `useRouter` hook from Next.js to get the `bookId` from the URL query parameters.

2. It then uses the `useAuth` hook to verify if the user is authenticated. If not, it redirects the user to the login page.

3. The component fetches the book data from Firebase Firestore using the `getBook` function from `../../firebase/firestore-book`. It updates the state variables `book` and `isLoadingBook` accordingly.

4. The component uses a state variable `content` to keep track of the currently selected content view. It also defines an object `availableContents` that maps the content names to their corresponding component imports.

5. When the user selects a different content view through the navigation bar (`BookNavBar`), the `setContent` function is called to update the `content` state variable.

6. The `RenderedContent` variable is then set based on the selected `content`, or it defaults to `OverviewContent` if the selected content is not available.

7. The `BookPage` component renders the `BookNavBar` at the top and the content view (`RenderedContent`) in the main section.

8. If the user is not authenticated or the book data is still loading, a circular progress indicator is shown.

## Example

Below is an example of how to use the `BookPage` component with custom content views:

```jsx
import BookPage from 'path/to/BookPage';
import CustomContent from 'path/to/CustomContent';

const MyBookPage = () => {
  return (
    <BookPage>
      <CustomContent />
    </BookPage>
  );
};
```

In this example, the `CustomContent` component will be rendered as the content view inside the `BookPage`. Make sure to adjust the import paths accordingly based on your project structure.