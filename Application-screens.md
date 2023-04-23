* [[Main screen|Application screens#Main screen]]
* [[BoardList screen|Application screens#BoardList screen]]
* [[EditBoard screen|Application screens#EditBoard screen]]
* [[EditBoardCells screen|Application screens#EditBoardCells screen]]
* [[EditCell screen|Application screens#EditCell screen]]
* [[SelectImage screen|Application screens#SelectImage screen]]
* [[ChoosePicto screen|Application screens#ChoosePicto screen]]

# Main screen
It displays the currently selected board. When the user touches any cell, the associated image and text are copied to the output bar displayed on top.
The user can touch as many cells as she wants. Images are added to the output bar sequentially.
## Buttons/menus
- **Play** button: Speaks out the text currently shown in the output bar.
- **Delete** button: Clears the content of the output bar.
- **Menu** > _Boards_: opens [[BoardList screen|Application screens#BoardList screen]] with all the boards defined in the app. 

# BoardList screen
It shows the list of boards. Every item in the list shows a small thumbnail and a name. 

The currently selected board, i.e. the board displayed on the main screen, is highlighted with a small sign (e.g. a star or a tick)

## Buttons
- **FAB** ('+' sign): It creates a new board 
## Navigation
Back key will move back to [[Main screen|Application screens#Main screen]].

Clicking on the FAB button or on any board will move to the [[EditBoard screen|Application screens#EditBoard screen]].

# EditBoard screen
It allows updating the properties of a specific board:
* Board name
* Board thumbnail
* Board width (number of columns)
* Board height (number of rows)
* Selected flag (is this the board shown in [[Main screen|Application screens#Main screen]])?

The changes will only be saved to persistent memory when the "Confirm" button is clicked.

The title of the screen can be "New board" or "Update board".

## Buttons/menus
- **Confirm** button: It saves changes to persistent memory.
- **Cancel** button: It discards all the changes in the current screen.
- **Edit Cells** button: It opens the EditBoardCells screen.
- Click on thumbnail: It opens [[SelectImage screen|Application screens#SelectImage screen]].
- **Menu** > _Delete_: Deletes the current board

## Navigation
Back key and Confirm/Cancel/Delete buttons will move back to [[BoardList screen|Application screens#BoardList screen]].

Clicking on the board's thumbnail image will open [[SelectImage screen|Application screens#SelectImage screen]].

Clicking on Edit Cells button will open the [[EditBoardCells screen|Application screens#EditBoardCells screen]]. 


# EditBoardCells screen
It allows updating the content of any cell of a specific board. It shows the board with all its cells. The EditCell screen opens when the user touches a cell.

## Navigation
Back key will move back to [[EditBoard screen|Application screens#EditBoard screen]].

Clicking on any cell will open the [[EditCell screen|Application screens#EditCell screen]].


# EditCell screen
It allows updating the properties of a specific cell:
* Cell text
* Cell image

The changes will only be saved to persistent memory when the "Confirm" button is clicked.

The title of the screen can be "New cell" or "Update cell".

## Buttons/menus
- **Confirm** button: It saves changes to persistent memory.
- **Cancel** button: It discards all the changes in the current screen.
- Click on image: It opens [[SelectImage screen|Application screens#SelectImage screen]].
- **Menu** > _Delete_: Deletes the current cell.

## Navigation
Back key and Confirm/Cancel/Delete buttons will move back to [[EditBoardCells screen|Application screens#EditBoardCells screen]]. 

Clicking on the cell's image will open the [[SelectImage screen|Application screens#SelectImage screen]].

# SelectImage screen
It allows selecting an image from different sources:
* Arasaac API
* Camera
* Local storage

In the initial version of the app, only Arasaac API is supported and no image is stored locally on the device. The app just stores the URL of images in Arasaac server.

## Navigation
Back key or "Confirm"/"Cancel" buttons will go back to the calling screen with the data of the selected image. 

Arasaac button opens [[ChoosePicto screen|Application screens#ChoosePicto screen]]. 


# ChoosePicto screen
It enables searching the Arasaac API with a query string. When the user clicks on the Search button, the query is sent to the API and a list of related pictograms is retrieved and displayed.

## Buttons
- **Search** button: It uses Arasaac API to look for relevant pictograms using the string in the Search bar.
- **Cancel** button: Returns to the calling screen without selecting any pictogram.
- Click on any displayed pictogram: Returns to the calling screen with the info (URL, text) of the selected picotgram.

## Navigation
Always go back to the calling screen.

