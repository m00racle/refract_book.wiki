This documentation provides an overview of the functions defined in `firebase/firestore-book.js`, which is responsible for managing books in Firestore. The functions handle the creation, retrieval, editing, and deletion of book documents in the Firestore database.

### `addBook(uid, bookData)`

This function is responsible for adding a new book document to Firestore under the specified user ID (`uid`).

#### Parameters:

- `uid`: The user ID associated with the book.
- `bookData`: An object containing the data for the book to be added. It includes properties like `name`, `initial`, `email`, `business_type`, `npwp`, and `logoFile`.

#### Return Value:

- The function does not return anything.

### `getAllBooks(uid, setBooks, setIsLoadingBooks)`

This function retrieves all books related to a specific user ID (`uid`) from Firestore.

#### Parameters:

- `uid`: The user ID to fetch books for.
- `setBooks`: A function to set the state with the fetched books data.
- `setIsLoadingBooks`: A function to set the state to indicate if books are still loading.

#### Return Value:

- The function returns a Firestore unsubscribe function. You can use this function to stop listening to database changes.

### `getBook(bookId, setBook, setIsLoadingBooks)`

This function retrieves a specific book document from Firestore based on the provided book ID (`bookId`).

#### Parameters:

- `bookId`: The ID of the book document to retrieve.
- `setBook`: A function to set the state with the fetched book data.
- `setIsLoadingBooks`: A function to set the state to indicate if the book is still loading.

#### Return Value:

- The function returns a Firestore unsubscribe function. You can use this function to stop listening to real-time changes to the book document.

### `editBook()`

This function is currently empty and does not have any implementation. It is meant to be used for editing a specific book document in Firestore.

#### Parameters:

- None

#### Return Value:

- The function does not return anything.

### `deleteBook(bookId, uid)`

This function deletes a specific book document from Firestore and the associated data from Cloud Storage.

#### Parameters:

- `bookId`: The ID of the book document to delete.
- `uid`: The user ID associated with the book document.

#### Return Value:

- The function does not return anything.

### `deleteStorageFolder(folderPath)`

This function deletes the entire content of a Cloud Storage folder, including its files and subfolders, recursively.

#### Parameters:

- `folderPath`: The path of the folder in Cloud Storage to be deleted.

#### Return Value:

- The function does not return anything.

## Usage Example

```javascript
// Example Usage of getAllBooks

import React, { useEffect, useState } from 'react';
import { getAllBooks } from './firebase/firestore-book';

function BookList({ uid }) {
  const [books, setBooks] = useState([]);
  const [isLoadingBooks, setIsLoadingBooks] = useState(true);

  useEffect(() => {
    // Fetch all books for the specified user ID
    const unsubscribe = getAllBooks(uid, setBooks, setIsLoadingBooks);

    // Clean up the subscription when the component unmounts
    return () => unsubscribe();
  }, [uid]);

  if (isLoadingBooks) {
    return <p>Loading books...</p>;
  }

  return (
    <div>
      <h2>Books:</h2>
      {books.map((book) => (
        <div key={book.id}>
          <p>Name: {book.name}</p>
          <p>Email: {book.email}</p>
          {/* Display other book information */}
        </div>
      ))}
    </div>
  );
}

export default BookList;
```

Please note that this documentation is intended to provide an overview of the functions and their usage. The actual implementation may vary depending on the specific needs and structure of your application.

## Comment Docs
```javascript
/**
 * Handle Firestore Book Management
 * @module firebase/firestore-book
 */

import { addDoc, collection, getDoc, getDocs, limit, onSnapshot, orderBy, query, where, doc, deleteDoc } from 'firebase/firestore';
import { db } from './firebase';
import { deleteStorageFolder, uploadImageToStorage } from './storage';

/**
 * Collection name for books in Firestore.
 * @constant {string}
 */
const BOOK_COLLECTION = 'books';

/**
 * Add a new book to Firestore.
 *
 * @async
 * @param {string} uid - The user ID associated with the book.
 * @param {Object} bookData - An object containing the data for the book to be added.
 * @param {string} bookData.name - The name of the book.
 * @param {string} bookData.initial - The book's initials.
 * @param {string} bookData.email - The email associated with the book.
 * @param {string} bookData.selectedCompanyType - The business type of the book.
 * @param {string} bookData.npwp - The NPWP (Nomor Pokok Wajib Pajak) of the book.
 * @param {File} bookData.logoFile - The logo image file of the book.
 * @throws {Error} If an error occurs while adding the book to Firestore.
 * @returns {Promise<void>} Resolves when the book is successfully added to Firestore.
 */
export async function addBook(uid, bookData) {
  // Implementation details...
}

/**
 * Retrieve all books related to a specific user ID from Firestore.
 *
 * @async
 * @param {string} uid - The user ID to fetch books for.
 * @param {Function} setBooks - A function to set the state with the fetched books data.
 * @param {Function} setIsLoadingBooks - A function to set the state to indicate if books are still loading.
 * @throws {Error} If an error occurs while querying the books from Firestore.
 * @returns {Function} A Firestore unsubscribe function to stop listening to database changes.
 */
export async function getAllBooks(uid, setBooks, setIsLoadingBooks) {
  // Implementation details...
}

/**
 * Retrieve a specific book from Firestore based on the provided book ID.
 *
 * @async
 * @param {string} bookId - The ID of the book document to retrieve.
 * @param {Function} setBook - A function to set the state with the fetched book data.
 * @param {Function} setIsLoadingBooks - A function to set the state to indicate if the book is still loading.
 * @throws {Error} If an error occurs while getting the book from Firestore.
 * @returns {Function} A Firestore unsubscribe function to stop listening to real-time changes to the book document.
 */
export async function getBook(bookId, setBook, setIsLoadingBooks) {
  // Implementation details...
}

/**
 * Edit a specific book in Firestore (not implemented yet).
 *
 * @async
 * @throws {Error} This function is currently empty and does not have any implementation.
 * @returns {Promise<void>} This function currently does not return anything.
 */
export async function editBook() {
  // Implementation details...
}

/**
 * Delete a specific book from Firestore and its associated data from Cloud Storage.
 *
 * @async
 * @param {string} bookId - The ID of the book document to delete.
 * @param {string} uid - The user ID associated with the book document.
 * @throws {Error} If an error occurs while deleting the book or its associated data.
 * @returns {Promise<void>} Resolves when the book and its data are successfully deleted.
 */
export async function deleteBook(bookId, uid) {
  // Implementation details...
}

/**
 * Delete the entire content of a Cloud Storage folder, including its files and subfolders, recursively.
 *
 * @async
 * @param {string} folderPath - The path of the folder in Cloud Storage to be deleted.
 * @throws {Error} If an error occurs while deleting the folder and its content.
 * @returns {Promise<void>} Resolves when the folder and its content are successfully deleted.
 */
export async function deleteStorageFolder(folderPath) {
  // Implementation details...
}
```