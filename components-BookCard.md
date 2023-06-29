This code located in `/components/BookCard.js`

This component is used as Paper representing one book.

## Documentation
Here's the documentation for the code in `/components/BookCard.js`:

```jsx
/**
 * BookCard Component
 * 
 * A component that represents a book card with edit and delete functionality.
 * 
 * @param {number} bookId - The ID of the book.
 * @param {object} bookData - The data object representing the book.
 * @param {function} deleteFunc - The function to handle book deletion.
 * @returns {JSX.Element} BookCard component.
 */
export default function BookCard({ bookId, bookData, deleteFunc }) {
  const [openDeleteDialog, setOpenDeleteDialog] = useState(false);
  const router = useRouter();

  /**
   * Handle the click event for editing the book.
   * Redirects the user to the book edit page.
   */
  const handleEditClick = () => {
    router.push(`/book/${bookId}`);
  };

  /**
   * Handle the click event for deleting the book.
   * Opens the delete confirmation dialog.
   */
  const handleDeleteClick = () => {
    setOpenDeleteDialog(true);
  };

  /**
   * Handle the close event of the delete confirmation dialog.
   * Closes the dialog.
   */
  const handleDeleteDialogClose = () => {
    setOpenDeleteDialog(false);
  };

  /**
   * Handle the click event for confirming the book deletion.
   * Deletes the book and closes the dialog.
   */
  const handleDeleteYesClick = () => {
    deleteFunc(bookId);
    handleDeleteDialogClose();
  };

  return (
    <Grid item xs={4}>
      <Paper elevation={3} >
        <Box display="flex" justifyContent="space-between">
          <Typography variant='subtitle' component='h2' marginLeft={"1em"}>{bookData.name}</Typography>
          <Stack direction="row" spacing={"0.5em"}>
            <Fab color='primary' aria-label='edit book' onClick={handleEditClick}><ModeEditOutlineIcon /></Fab>
            <Fab color='secondary' aria-label='delete book' onClick={handleDeleteClick}><DeleteForeverIcon /></Fab>
            {/* Dialog for delete book confirmation */}
            <Dialog
              open={openDeleteDialog}
              onClose={handleDeleteDialogClose}
              aria-labelledby='alert-delete-dialog-title'
              aria-describedby='alert-delete-dialog-description'
            >
              <DialogTitle id="alert-delete-dialog-title">
                {"Delete the book?"}
              </DialogTitle>
              <DialogContent>
                <DialogContentText id="alert-delete-dialog-description">
                  This action is irreversible. Once the book is deleted, you cannot restore it.
                </DialogContentText>
              </DialogContent>
              <DialogActions>
                <Button onClick={handleDeleteDialogClose}>Cancel</Button>
                <Button onClick={handleDeleteYesClick}>Yes, delete</Button>
              </DialogActions>
            </Dialog>
          </Stack>
        </Box>
      </Paper>
    </Grid>
  );
}
```

This documentation provides an overview of the `BookCard` component, its props, and the functionality it provides. Each function and event handler is explained with its purpose and usage.
