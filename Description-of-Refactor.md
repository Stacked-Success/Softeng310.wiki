# Refactor 1: Image Management Centralisation

## What was changed
Previously, the GameBoardController class handled loading and assigning Tetrimino images using hardcoded file paths and names in multiple locations, specifically within the setNextPieceView() and setHoldPieceView() methods. Each image was individually referenced, scattering the image-handling logic throughout the class.

In the refactored code, a new TetriminoImageManager class was introduced to centralise image management. This class follows the singleton pattern to load and retrieve Tetrimino images. It maps each Tetrimino class to its corresponding image, with paths that can be dynamically altered.

## How maintainability was improved
By extracting image management into the TetriminoImageManager, the GameBoardController now focuses solely on game logic and UI control, following the Single Responsibility Principle. Centralising image management reduces duplication and ensures that future changes, such as adding new Tetrimino images, require modifications in one place. Since image paths are no longer hardcoded, updates to file structures or resources can be handled in the TetriminoImageManager, rather than across multiple locations. This refactor also addresses the technical debt initially introduced to quickly add default images. By eliminating the scattered, hardcoded logic, it resolves what would have been difficult to maintain as the codebase expanded, resulting in a more scalable and cleaner design.

## Examples of code changes that would be easier and benefits in A2
The refactor made adding new themes/images simpler. For example, in A2, we implemented a feature where users could select different Tetrimino skins based on their high score. The centralised TetriminoImageManager streamlined this by allowing the game to automatically load images like IShape.png and JShape.png from the new theme folder without modifying the GameBoardController.

This made it easier to add new themes and ensured consistency across the application. Additionally, if the directory structure changed or new images were added, updates could be made solely in the TetriminoImageManager, without further changes elsewhere. This modularity also made testing more efficient, improving overall system robustness.

## Code Examples
<img width="899" alt="image" src="https://github.com/user-attachments/assets/f70dc831-0c91-4dea-b1e2-19efe0a56e06">
<img width="878" alt="image" src="https://github.com/user-attachments/assets/e417614c-0136-4c19-bdea-55d45569ab36">

<img width="1039" alt="image" src="https://github.com/user-attachments/assets/6e97ebb6-3127-4e05-b1e4-68fa92c68ba7">
<img width="775" alt="image" src="https://github.com/user-attachments/assets/41bc0d7a-bb38-4d35-bccb-125ea4986219">


#### (Word count for Refactor 1: 293 excluding headers)


# Refactor 2: Decoupling GameInstance and GameBoardController via Dependency Injection

## What was changed
This refactor decoupled GameBoardController from GameInstance and GameBoard using dependency injection through the GameStateManager interface. Previously, GameInstance and GameBoard depended directly on GameBoardController for tasks like updating scores and handling gameover events, which created tight coupling. By introducing the GameStateManager, methods such as updateScore() and gameOver() were moved to the interface, which GameBoardController now implements. This decoupling enhanced modularity and reduced reliance on direct interactions.

## How maintainability was improved
This refactor reduced technical debt by eliminating tight coupling between the game logic and UI, which had previously made the system difficult to modify without introducing errors. Dependency injection improved maintainability by allowing game logic and UI components to evolve independently. This clearer separation of responsibilities adheres to the Single Responsibility Principle, ensuring that GameInstance handles game logic and GameBoardController manages the UI, making the code easier to maintain and extend.

## Examples of code changes that would be easier and benefits in A2
This decoupling would make integrating new UI frameworks or updating existing UI components easier. For instance, if the game switched from JavaFX to another UI framework, changes would only apply to GameBoardController, leaving GameInstance untouched. Similarly, adding new graphical features, like animations or additional game statistics, could be done without affecting the game state logic, maintaining a clear separation between UI and game mechanics.

## Code Examples

<img width="545" alt="image" src="https://github.com/user-attachments/assets/daba237e-7cca-4a5f-ac10-7a936b538d02">
<img width="827" alt="image" src="https://github.com/user-attachments/assets/5eadc657-ac98-42b9-8467-20cedfdc99e0">
<img width="820" alt="image" src="https://github.com/user-attachments/assets/9f6336c3-42c8-4cb5-b6fd-998e3e123a0b">
<img width="819" alt="image" src="https://github.com/user-attachments/assets/31b7293f-6920-4508-ba7d-dd9bb2e5b1f0">





#### (Word count for Refactor 2: 200 excluding headers)

#### (Total word count: 293 + 200 = 493 excluding headers)

