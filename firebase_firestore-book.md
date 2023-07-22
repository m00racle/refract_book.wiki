This module (`firebase/firestore-book.js`) provides functions to manage books in Firestore, including adding, fetching, editing, and deleting books.

## Functions

### `addBook(uid, bookData)`

This function adds a new book to Firestore. It takes two parameters:

- `uid`: The user ID associated with the book.
- `bookData`: An object containing the book details, including `name`, `initial`, `email`, `selectedCompanyType`, `npwp`, and `logoFile`. `logoFile` should be the image file of the book logo to be uploaded.

```javascript
async function addBook(uid, bookData) {
    // Function to handle adding a new book to Firestore
    // ...
}
```

### `getAllBooks(uid, setBooks, setIsLoadingBooks)`

This function retrieves all books related to a specific `uid`. It takes three parameters:

- `uid`: The user ID to fetch the books for.
- `setBooks`: A function to set the fetched books in the component's state.
- `setIsLoadingBooks`: A function to control the loading state.

```javascript
async function getAllBooks(uid, setBooks, setIsLoadingBooks) {
    // Function to fetch all books related to specific uid
    // ...
}
```

### `getBook(bookId, setBook, setIsLoadingBooks)`

This function retrieves a specific book based on its `bookId`. It takes three parameters:

- `bookId`: The ID of the book to fetch.
- `setBook`: A function to set the fetched book in the component's state.
- `setIsLoadingBooks`: A function to control the loading state.

```javascript
async function getBook(bookId, setBook, setIsLoadingBooks) {
    // Function to fetch a specific book
    // ...
}
```

### `editBook()`

This function is intended to handle the editing of a specific book. You can implement this function to suit your specific requirements.

```javascript
async function editBook() {
    // Function to edit a specific book
    // ...
}
```

### `deleteBook(bookId, uid)`

This function deletes a specific book and its related images from both Firestore and Firebase Cloud Storage. It takes two parameters:

- `bookId`: The ID of the book to be deleted.
- `uid`: The user ID associated with the book.

```javascript
async function deleteBook(bookId, uid) {
    // Function to delete a specific book and its related images
    // ...
}
```

**Note:** Ensure that you have implemented the required functions (`uploadImageToStorage` and `deleteStorageFolder`) from `firebase/storage.js` to handle image upload and deletion in Firebase Cloud Storage.

These functions provide the necessary functionality to manage books in Firestore, and they can be used in your React application to handle book-related operations effectively.