Sure! Below is the documentation for your `firebase/storage.js` file:

```js
/*  
Handle the cloud storage management
*/

/**
 * Uploads an image file to Firebase Cloud Storage.
 * 
 * @param {File} file - The image file to be uploaded.
 * @param {string} filePath - The storage path where the file should be uploaded.
 * @param {string} fileType - The file type (e.g., 'png', 'jpg', 'jpeg') of the image file.
 * @returns {Promise<string>} - A Promise that resolves with the download URL of the uploaded image.
 */
export async function uploadImageToStorage(file, filePath, fileType) {
    const storageRef = ref(storage, filePath);

    await uploadBytes(storageRef, file, {
        contentType: `image/${fileType}`,
    });

    // Get the download URL of the uploaded file
    const downloadUrl = await getDownloadURL(storageRef);
    
    return downloadUrl;
}

/**
 * Deletes the entire content of a folder in Firebase Cloud Storage.
 * This function recursively deletes all files and subfolders within the specified folder path.
 * 
 * @param {string} folderPath - The storage path of the folder to be deleted.
 */
export async function deleteStorageFolder(folderPath) {
    const listRef = ref(storage, folderPath);
    
    // Start deleting the directory

    await listAll(listRef)
        .then((res) => {
            // Recursively delete all subfolders
            res.prefixes.forEach(async (folderRef) => {
                // Call deleteStorageFolder recursively for each subfolder
                await deleteStorageFolder(folderRef.fullPath)
                    .catch((error) => {
                        console.error('Error on recursive delete: ', error);
                    });
            });

            // Delete all items (files) in the current folder
            res.items.forEach(async (itemRef) => {
                await deleteObject(itemRef)
                    .catch((error) => {
                        console.error('Error deleting the item: ', error);
                    });
            });
        }).catch((error) => {
            console.error('Failed to delete folder: ', error);
        });
}
```

The provided documentation includes JSDoc comments that describe each function's purpose, parameters, and return values. Additionally, error handling has been added to handle any possible errors during the recursive delete process. This should help you effectively manage the cloud storage and handle file uploads and deletions in your Firebase project.