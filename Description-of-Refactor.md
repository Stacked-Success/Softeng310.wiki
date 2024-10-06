## Refactor 1: Image Management Centralisation

### What was changed
Previously, the GameBoardController class handled loading and assigning Tetrimino images using hardcoded file paths and names in multiple locations, specifically within the setNextPieceView() and setHoldPieceView() methods. Each image was individually referenced, scattering the image-handling logic throughout the class.

In the refactored code, a new TetriminoImageManager class was introduced to centralise image management. This class follows the singleton pattern to load and retrieve Tetrimino images. It maps each Tetrimino class to its corresponding image, with paths that can be dynamically altered.

### How maintainability was improved
By extracting image management into the TetriminoImageManager, the GameBoardController now focuses solely on game logic and UI control, following the Single Responsibility Principle. Centralising image management reduces duplication and ensures that future changes, such as adding new Tetrimino images, require modifications in one place. Since image paths are no longer hardcoded, updates to file structures or resources can be handled in the TetriminoImageManager, rather than across multiple locations. This refactor also addresses the technical debt initially introduced to quickly add default images. By eliminating the scattered, hardcoded logic, it resolves what would have been difficult to maintain as the codebase expanded, resulting in a more scalable and cleaner design.

### Examples of code changes that would be easier and benefits in A2
The refactor made adding new themes or images simpler. For example, in A2, we implemented a feature where users could select different Tetrimino skins based on their high score. The centralised TetriminoImageManager streamlined this by allowing the game to automatically load images like IShape.png and JShape.png from the new theme folder without modifying the GameBoardController.

This made it easier to add new themes and ensured consistency across the application. Additionally, if the directory structure changed or new images were added, updates could be made solely in the TetriminoImageManager, without further changes elsewhere. This modularity also made testing more efficient, improving overall system robustness.

### Codebase changes
<img width="899" alt="image" src="https://github.com/user-attachments/assets/f70dc831-0c91-4dea-b1e2-19efe0a56e06">
<img width="878" alt="image" src="https://github.com/user-attachments/assets/e417614c-0136-4c19-bdea-55d45569ab36">

<img width="843" alt="image" src="https://github.com/user-attachments/assets/9c79156d-2926-4dc6-bb20-cb219a833caf">
<img width="775" alt="image" src="https://github.com/user-attachments/assets/41bc0d7a-bb38-4d35-bccb-125ea4986219">




#### (Word count: 294 excluding headers)


