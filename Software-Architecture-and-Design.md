# Overview

There are three main types of components in the Suji application:
1. the game logic components
2. the various windows
3. the controller classes that mediate between the above two

Clearly, the above three classes fall quite nicely into a Model-View-Controller architecture, as such the application has adopted the MVC pattern as it's primary architecture. Currently, the models are contained with the `logic` package and the controllers within the `ui` package, with the views represented by JavaFX `FXML` files.