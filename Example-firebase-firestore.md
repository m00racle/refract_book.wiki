Documentation for expense-tracker `firebase/firestore.js`:
```js
/**
 * Firestore Functions
 */

import {
  addDoc,
  collection,
  deleteDoc,
  doc,
  onSnapshot,
  orderBy,
  query,
  setDoc,
  where,
} from 'firebase/firestore';
import { db } from './firebase';
import { getDownloadURL } from './storage';

/**
 * Name of receipt collection in Firestore.
 */
const RECEIPT_COLLECTION = 'receipts';

/**
 * Adds a receipt to Firestore with the given receipt information.
 * @param {string} uid - User ID who the expense is for.
 * @param {string} date - Date of purchase.
 * @param {string} locationName - Name of the location.
 * @param {string} address - Address at which the purchase was made.
 * @param {Array} items - Items purchased.
 * @param {number} amount - Amount of the expense.
 * @param {string} imageBucket - Bucket at which the receipt image is stored in Firebase Storage.
 */
export function addReceipt(uid, date, locationName, address, items, amount, imageBucket) {
  addDoc(collection(db, RECEIPT_COLLECTION), {
    uid,
    date,
    locationName,
    address,
    items,
    amount,
    imageBucket,
  });
}

/**
 * Returns a list of all receipts for the given user ID (uid).
 * Each receipt object contains the following properties:
 * - id: Receipt ID.
 * - uid: User ID of the receipt.
 * - date: Date of purchase.
 * - locationName: Name of the location.
 * - address: Address at which the purchase was made.
 * - items: Items purchased.
 * - amount: Amount of the expense.
 * - imageBucket: Bucket at which the receipt image is stored in Firebase Storage.
 * - imageUrl: Download URL of the stored receipt image.
 * @param {string} uid - User ID of which the receipts are for.
 * @param {function} setReceipts - Function to set the list of receipts.
 * @param {function} setIsLoadingReceipts - Function to set the loading state of receipts.
 * @returns {function} - Unsubscribe function to stop listening for changes.
 */
export async function getReceipts(uid, setReceipts, setIsLoadingReceipts) {
  const receiptsQuery = query(
    collection(db, RECEIPT_COLLECTION),
    where('uid', '==', uid),
    orderBy('date', 'desc')
  );

  const unsubscribe = onSnapshot(receiptsQuery, async (snapshot) => {
    let allReceipts = [];
    for (const documentSnapshot of snapshot.docs) {
      const receipt = documentSnapshot.data();
      allReceipts.push({
        ...receipt,
        date: receipt['date'].toDate(),
        id: documentSnapshot.id,
        imageUrl: await getDownloadURL(receipt['imageBucket']),
      });
    }
    setReceipts(allReceipts);
    setIsLoadingReceipts(false);
  });
  return unsubscribe;
}

/**
 * Updates the receipt with the given document ID (docId) with the provided information.
 * @param {string} docId - Document ID of the receipt to update.
 * @param {string} uid - User ID who the expense is for.
 * @param {string} date - Date of purchase.
 * @param {string} locationName - Name of the location.
 * @param {string} address - Address at which the purchase was made.
 * @param {Array} items - Items purchased.
 * @param {number} amount - Amount of the expense.
 * @param {string} imageBucket - Bucket at which the receipt image is stored in Firebase Storage.
 */
export function updateReceipt(docId, uid, date, locationName, address, items, amount, imageBucket) {
  setDoc(doc(db, RECEIPT_COLLECTION, docId), {
    uid,
    date,
    locationName,
    address,
    items,
    amount,
    imageBucket,
  });
}

/**
 * Deletes the receipt with the given ID.
 * @param {string} id - ID of the receipt to delete.
 */
export function deleteReceipt(id) {
  deleteDoc(doc(db, RECEIPT_COLLECTION, id));
}

```

## Deeper look
Certainly! Here's a more detailed documentation of the code in `firebase/firestore.js`:

```js
/**
 * Firestore Functions
 */

import {
  addDoc,
  collection,
  deleteDoc,
  doc,
  onSnapshot,
  orderBy,
  query,
  setDoc,
  where,
} from 'firebase/firestore';
import { db } from './firebase';
import { getDownloadURL } from './storage';

/**
 * Name of the Firestore collection for receipts.
 */
const RECEIPT_COLLECTION = 'receipts';

/**
 * Adds a receipt to Firestore with the given receipt information.
 * @param {string} uid - The user ID who the expense is for.
 * @param {string} date - The date of the purchase.
 * @param {string} locationName - The name of the location.
 * @param {string} address - The address at which the purchase was made.
 * @param {Array} items - The items purchased.
 * @param {number} amount - The amount of the expense.
 * @param {string} imageBucket - The bucket where the receipt image is stored in Firebase Storage.
 */
export function addReceipt(uid, date, locationName, address, items, amount, imageBucket) {
  addDoc(collection(db, RECEIPT_COLLECTION), {
    uid,
    date,
    locationName,
    address,
    items,
    amount,
    imageBucket,
  });
}
```
The `addReceipt` function adds a new receipt to the Firestore database. It takes various parameters such as `uid` (user ID), `date`, `locationName`, `address`, `items`, `amount`, and `imageBucket`. It uses the `addDoc` function from Firestore to create a new document in the `receipts` collection with the provided data.

```js
/**
 * Returns a list of all receipts for the given user ID (uid).
 * Each receipt object contains the following properties:
 * - id: The ID of the receipt.
 * - uid: The user ID of the receipt.
 * - date: The date of purchase.
 * - locationName: The name of the location.
 * - address: The address at which the purchase was made.
 * - items: The items purchased.
 * - amount: The amount of the expense.
 * - imageBucket: The bucket where the receipt image is stored in Firebase Storage.
 * - imageUrl: The download URL of the stored receipt image.
 * @param {string} uid - The user ID for which to fetch the receipts.
 * @param {function} setReceipts - A function to set the list of receipts.
 * @param {function} setIsLoadingReceipts - A function to set the loading state of receipts.
 * @returns {function} - An unsubscribe function to stop listening for changes.
 */
export async function getReceipts(uid, setReceipts, setIsLoadingReceipts) {
  const receiptsQuery = query(
    collection(db, RECEIPT_COLLECTION),
    where('uid', '==', uid),
    orderBy('date', 'desc')
  );

  const unsubscribe = onSnapshot(receiptsQuery, async (snapshot) => {
    let allReceipts = [];
    for (const documentSnapshot of snapshot.docs) {
      const receipt = documentSnapshot.data();
      allReceipts.push({
        ...receipt,
        date: receipt['date'].toDate(),
        id: documentSnapshot.id,
        imageUrl: await getDownloadURL(receipt['imageBucket']),
      });
    }
    setReceipts(allReceipts);
    setIsLoadingReceipts(false);
  });
  return unsubscribe;
}
```
The `getReceipts` function retrieves a list of all receipts for a given user ID (`uid`). It takes three parameters: `uid`, `setReceipts`, and `setIsLoadingReceipts`. It uses the `query` function to create a query that filters the receipts collection based on the user ID and orders the results by date in descending order. The `onSnapshot` function listens for real-time changes in the query results and updates the `allReceipts` array accordingly. It also retrieves the download URL for the receipt image using the `getDownloadURL` function from `./storage`. Finally, it sets the retrieved receipts using the `setReceipts` function and sets the loading state to `false` using the `setIsLoadingReceipts` function. The function returns an unsubscribe function to stop listening for changes.

```js
/**
 * Updates the receipt with the given document ID (docId) with the provided information.
 * @param {string} docId - The document ID of the receipt to update.
 * @param {string} uid - The user ID who the expense is for.
 * @param {string} date - The date of purchase.
 * @param {string} locationName - The name of the location.
 * @param {string} address - The address at which the purchase was made.
 * @param {Array} items - The items purchased.
 * @param {number} amount - The amount of the expense.
 * @param {string}

imageBucket - The bucket where the receipt image is stored in Firebase Storage.
 */
export function updateReceipt(docId, uid, date, locationName, address, items, amount, imageBucket) {
  setDoc(doc(db, RECEIPT_COLLECTION, docId), {
    uid,
    date,
    locationName,
    address,
    items,
    amount,
    imageBucket,
  });
}
```
The `updateReceipt` function updates an existing receipt in Firestore with the provided information. It takes the document ID (`docId`) of the receipt to update, along with the other receipt information such as `uid`, `date`, `locationName`, `address`, `items`, `amount`, and `imageBucket`. It uses the `setDoc` function to update the document in the Firestore collection.

```js
/**
 * Deletes the receipt with the given ID.
 * @param {string} id - The ID of the receipt to delete.
 */
export function deleteReceipt(id) {
  deleteDoc(doc(db, RECEIPT_COLLECTION, id));
}
```
The `deleteReceipt` function deletes a receipt from Firestore based on its ID (`id`). It uses the `deleteDoc` function to remove the document from the Firestore collection.

This documentation provides a detailed explanation of each function, its parameters, and what it does. It should help developers understand the purpose and usage of each function in the `firebase/firestore.js` file.

### addDoc
This is the new method on adding data (document) to Firestore database.

To add a document using the new `addDoc` method with multiple levels of nested collections and a custom document ID, you can use the following code:

```javascript
import { collection, doc, addDoc } from 'firebase/firestore';
import { db } from './firebase';

const USERS_COLLECTION = 'users';
const REVIEWS_COLLECTION = 'reviews';
const REPLIES_COLLECTION = 'replies';

// Adding a document with a custom document ID in nested collections
const userId = 'user1';
const reviewId = 'review2';
const replyId = 'reply3';

const data = {
  replyEmail: 'example@example.com',
  replyContent: 'This is the reply content',
  replyDate: new Date(),
};

const userDocRef = doc(collection(db, USERS_COLLECTION), userId);
const reviewDocRef = doc(collection(userDocRef, REVIEWS_COLLECTION), reviewId);
const replyDocRef = doc(collection(reviewDocRef, REPLIES_COLLECTION), replyId);

addDoc(replyDocRef, data)
  .then(() => {
    console.log('Document added successfully');
  })
  .catch((error) => {
    console.error('Error adding document:', error);
  });
```

In the code above, we first create a document reference for the `users/user1` document using `doc(collection(db, USERS_COLLECTION), userId)`. Then, we create a document reference for the nested `reviews/review2` document using `doc(collection(userDocRef, REVIEWS_COLLECTION), reviewId)`. Finally, we create a document reference for the nested `replies/reply3` document using `doc(collection(reviewDocRef, REPLIES_COLLECTION), replyId)`.

By passing the `replyDocRef` and the `data` object to the `addDoc` function, you can add the document with the specified custom document ID and the provided data.