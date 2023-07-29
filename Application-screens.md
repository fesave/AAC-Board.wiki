* [[Main screen|Application screens#main screen]]
* [[BoardsList screen|Application screens#BoardsList screen]]
* [[NewBoard screen|Application screens#NewBoard screen]]
* [[EditBoardCells screen|Application screens#EditBoardCells screen]]
* [[EditCell screen|Application screens#EditCell screen]]
* [[SearchPictogram screen|Application screens#SearchPictogram screen]]

# Main screen
![Slide1|alt="Main screen"](https://github.com/fesave/AAC-Board/assets/1650863/71902e8d-0b85-4a53-9de7-c1c44de13963)

It displays the currently selected board. When the user touches any cell, the associated image and text are copied to the output bar displayed on top.
The user can touch as many cells as she wants. Images are added to the output bar sequentially.
## Buttons/menus
- **Play** button: Speaks out the text corresponding to the pictograms currently shown in the output bar.
- **Clear** button: Clears the content of the output bar.
- **Delete** button: Removes the last pictogram added to the output bar.
- **Menu** icon: Opens [[BoardsList screen|Application screens#BoardsList screen]] with all the boards defined in the app. 

# BoardsList screen
![Slide2|alt="Boards list screen"](https://github.com/fesave/AAC-Board/assets/1650863/eee95e57-46ae-4dba-bb22-a43021c0de40)

It shows the list of boards. Every item in the list shows a small thumbnail and a name. 

The currently selected board, i.e. the board displayed on the main screen, is highlighted with a black star.

## Buttons
- **FAB** ('+' sign): It creates a new board 
## Navigation
Back key will move back to [[Main screen|Application screens#Main screen]].

Clicking on the FAB button will move to the [[NewBoard screen|Application screens#NewBoard screen]].

Clicking on the '>' sign at the right side of a listed board will move to the [[EditBoardCells screen|Application screens#EditBoardCells screen]].

# NewBoard screen
![Slide3|alt="New board screen"](https://github.com/fesave/AAC-Board/assets/1650863/a613f080-3c5b-4605-9864-2e6961a5de9b)

It allows updating the properties of a specific board:
* Board name
* Board thumbnail
* Board width (number of columns)
* Board height (number of rows)

The changes will only be saved to persistent memory when the "Create" button is clicked.

## Buttons
- **Create** button: It saves changes to persistent memory and moves to [[EditBoardCells screen|Application screens#EditBoardCells screen]].
- **Cancel** button: It discards all the changes in the current screen and moves back to [[BoardsList screen|Application screens#BoardsList screen]].
- Click on thumbnail: It opens [[SearchPictogran screen|Application screens#SearchPictogram screen]].

## Navigation
Back key and Cancel button will move back to [[BoardsList screen|Application screens#BoardsList screen]].

Clicking on the board's thumbnail image will open [[SearchPictogram screen|Application screens#SearchPictogram screen]].

Clicking on Create button will open the [[EditBoardCells screen|Application screens#EditBoardCells screen]]. 


# EditBoardCells screen
![Slide5|alt="Edit board cells screen"](https://github.com/fesave/AAC-Board/assets/1650863/0843bc33-51a7-4633-ac70-e21b5aada3a7)

It allows updating the content of any cell of a specific board. It shows the board with all its cells. The EditCell screen opens when the user touches a cell.

## Navigation
Back key and 'Save' button will move back to [[BoardsList screen|Application screens#BoardsList screen]].

'Delete' button will remove the current board and its cells from persistent memory and move back to [[BoardsList screen|Application screens#BoardsList screen]].

Clicking on any cell will open the [[EditCell screen|Application screens#EditCell screen]].


# EditCell screen
![Slide6|alt="Edit cell screen"](https://github.com/fesave/AAC-Board/assets/1650863/179c0b46-b451-47a4-b81d-a25445f266e2)

It allows updating the properties of a specific cell:
* Cell text
* Cell pictogram

The changes will only be saved to persistent memory when the "Save" button is clicked.

## Buttons
- **Save** button: It saves changes to persistent memory and go back to [[EditBoardCells screen|Application screens#EditBoardCells screen]].
- **Cancel** button or back key: It discards all the changes in the current screen and go back to [[EditBoardCells screen|Application screens#EditBoardCells screen]].
- Click on image: It opens [[SearchPictogram screen|Application screens#SearchPictogram screen]].

## Navigation
Back key and Cancel/Save buttons will move back to [[EditBoardCells screen|Application screens#EditBoardCells screen]]. 

Clicking on the cell's image will open the [[SearchPictogram screen|Application screens#SearchPictogram screen]].


# SearchPictogram screen
![Slide4|alt="Search pictogram screen"](https://github.com/fesave/AAC-Board/assets/1650863/e9ea418a-b021-48f3-ba38-64fcf39afd3a)

It enables searching the Arasaac API with a query string. When the user clicks on the Search button, the query is sent to the API and a list of related pictograms is retrieved and displayed.

## Buttons
- **Search** button: It uses Arasaac API to look for relevant pictograms using the string in the Search bar.
- **Cancel** button: Returns to the calling screen without selecting any pictogram.
- Click on any displayed pictogram: Returns to the calling screen with the info (URL, text) of the selected pictogram.

## Navigation
Always go back to the calling screen either clicking on back key or 'Cancel' button or clicking on a pictogram. 

