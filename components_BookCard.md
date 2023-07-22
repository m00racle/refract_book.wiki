The `BookCard` component (`components/BookCard.js`) represents a card displaying information about a book in your application. It allows users to view book details, edit book information, and delete the book.

## Props

- `bookId` (string): The unique ID of the book.
- `bookData` (object): An object containing book details, including `name` and `logoUrl`.
- `deleteFunc` (function): A function to delete the book.

## Component Structure

The `BookCard` component consists of the following elements:

1. **Paper**: A Material-UI `Paper` component that acts as the card container.
2. **Box**: A Material-UI `Box` component that contains the book logo, name, and action buttons.
3. **img**: An `img` element displaying the book logo.
4. **Typography**: A Material-UI `Typography` component displaying the book name.
5. **Fab**: Material-UI `Fab` components for editing and deleting the book.
6. **Dialog**: A Material-UI `Dialog` component that appears when the user clicks the delete button, asking for confirmation.

## Component Functionality

- The component displays the book logo and name on the card.
- When the user clicks the "Edit" button (pencil icon), they are directed to the book edit page (`/book/${bookId}`) using Next.js `useRouter`.
- When the user clicks the "Delete" button (trash icon), a delete confirmation dialog opens.
- The delete confirmation dialog informs the user that the action is irreversible and asks for confirmation.
- If the user clicks "Yes, delete," the `deleteFunc` prop is called to delete the book, and the dialog closes.
- If the user clicks "Cancel" or closes the dialog, the dialog closes without deleting the book.

**Note**: The `deleteFunc` prop should be a function that handles the deletion of the book from Firestore and Firebase Cloud Storage. Ensure that the `deleteBook` function from `firebase/firestore-book.js` is passed as the `deleteFunc` prop to perform the delete operation.

## Example Usage

```jsx
import BookCard from 'components/BookCard';
// ...

const ExampleComponent = () => {
  // Sample book data
  const bookData = {
    name: 'Sample Book',
    logoUrl: 'http://example.com/sample-book-logo.png',
  };

  // Function to delete the book
  const deleteBookFunc = async (bookId) => {
    // Implement your logic to delete the book using the provided bookId
    // Call the deleteBook function from firestore-book.js
    try {
      await deleteBook(bookId, uid); // Replace uid with the appropriate user ID
      console.log('Book deleted successfully.');
    } catch (error) {
      console.error('Error deleting book: ', error);
    }
  };

  return (
    <BookCard bookId="book1" bookData={bookData} deleteFunc={deleteBookFunc} />
  );
};

export default ExampleComponent;
```

In the above example, we create an instance of the `BookCard` component, passing the `bookData` object and the `deleteBookFunc` function to handle book deletion. You can use this component within your application to display book information and handle book-related actions.