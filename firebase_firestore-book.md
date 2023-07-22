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

## Highlight: deleteBook function
Yes, you can use the `logoURL` data to delete the image from Firebase Cloud Storage. If the `logoURL` is a valid download URL that points to the specific image in Firebase Cloud Storage, you can extract the storage path from it and use that path to delete the image.

To achieve this, you need to extract the storage path from the `logoURL` and then use it to delete the corresponding image from Firebase Cloud Storage.

Here's an example of how you can do it:

1. Extract the storage path from the `logoURL`:

```javascript
const logoURL = "http://127.0.0.1:9199/v0/b/refract-book.appspot.com/o/c1sq6a3EpCDVNWlmlhTsFcpJrL5d%2F3%2Flogo.png?alt=media&token=d781b5f7-8f2b-4741-a38f-7f2671c9ba7b";

// Extract the storage path from the URL
const storagePath = logoURL.substring(logoURL.indexOf("/o/") + 3, logoURL.indexOf("?"));
console.log(storagePath); // "c1sq6a3EpCDVNWlmlhTsFcpJrL5d%2F3%2Flogo.png"
```

2. Use the `storagePath` to delete the image from Firebase Cloud Storage:

Now that you have the `storagePath`, you can use it to delete the image from Firebase Cloud Storage using the `deleteObject` function:

```javascript
import { ref, deleteObject } from 'firebase/storage';
import { storage } from './firebase';

async function deleteImageFromStorage(storagePath) {
  const imageRef = ref(storage, storagePath);
  try {
    await deleteObject(imageRef);
    console.log("Image deleted successfully.");
  } catch (error) {
    console.error("Error deleting image:", error);
  }
}

// Call the function with the extracted storage path
deleteImageFromStorage(storagePath);
```

By using the `logoURL` data to extract the storage path, you can now delete the corresponding image from Firebase Cloud Storage without relying on the Firebase Emulator. This approach should work in both the emulator and the actual Firebase Cloud Storage as long as the `logoURL` is a valid download URL for the image in storage.

### URL substring
This line of code is used to extract the storage path from the `logoURL`. The `logoURL` contains the URL of the image stored in Firebase Cloud Storage. The storage path is the part of the URL that uniquely identifies the location of the image within the Firebase Cloud Storage bucket.

Here's a breakdown of the code:

1. `logoURL.indexOf("/o/")`: This part finds the index of the substring `"/o/"` in the `logoURL`. The `"/o/"` is a key part of the URL that indicates the start of the object path in Firebase Cloud Storage.

2. `logoURL.indexOf("?")`: This part finds the index of the `?` character in the `logoURL`. The `?` character is used to separate the object path from the query parameters in the URL.

3. `logoURL.substring(logoURL.indexOf("/o/") + 3, logoURL.indexOf("?"))`: This part extracts the substring between the index of `"/o/"` and the index of `?` in the `logoURL`. The `+ 3` is used to skip the `"/o/"` part itself and start extracting the actual object path.

By using this code, you can extract the storage path from the `logoURL`, which can then be used to delete the corresponding image from Firebase Cloud Storage. The storage path is essential for identifying the specific image you want to delete from the storage bucket.