# Overview

There are three main types of components in the Suji application:
1. the game logic components
2. the Drawer classes
3. the controller classes that mediate between the above two

Clearly, the above three classes fall quite nicely into a Model-View-Controller architecture, as such the application has adopted the MVC pattern as it's primary architecture. Currently, the models are contained in the `logic` package,
the views in the `ui.drawer` package and the controllers in the `ui.controller` package.

# Component Diagram

![](diagrams/ComponentDiagram.svg)

# Deployment Diagram

![](diagrams/DeploymentDiagram.png)