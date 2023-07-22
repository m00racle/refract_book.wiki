This module (`firebase/storage.js`) provides functions to handle cloud storage operations in Firebase. It includes functions for uploading images to storage and deleting folders.

## Functions

### `uploadImageToStorage(file, filePath, fileType)`

This function uploads an image file to Firebase Cloud Storage at the specified `filePath`. It takes three parameters:

- `file`: The image file to upload.
- `filePath`: The path in Firebase Cloud Storage where the image will be stored.
- `fileType`: The type of the image file, such as 'jpeg', 'png', etc.

```javascript
async function uploadImageToStorage(file, filePath, fileType) {
    const storageRef = ref(storage, filePath);

    await uploadBytes(storageRef, file, {
        contentType: `image/${fileType}`,
    });

    // Get the download URL of the uploaded file
    const downloadUrl = await getDownloadURL(storageRef);

    return downloadUrl;
}
```

### `deleteStorageFolder(folderPath)`

This function deletes a specific folder in Firebase Cloud Storage. It takes one parameter:

- `folderPath`: The path of the folder to be deleted.

```javascript
async function deleteStorageFolder(folderPath) {
    const folderRef = ref(storage, folderPath);

    try {
        await deleteObject(folderRef);
        console.log(`Directory ${folderPath} is deleted`);
    } catch (error) {
        console.error(`Error deleting directory ${folderPath}: `, error);
        throw error;
    }
}
```

**Note:** Ensure that you have the necessary permissions set in your Firebase Storage Rules to allow deletion operations.

These functions provide a convenient way to manage cloud storage for your Firebase project. You can use `uploadImageToStorage` to upload images and other files, and `deleteStorageFolder` to delete specific folders in Firebase Cloud Storage.