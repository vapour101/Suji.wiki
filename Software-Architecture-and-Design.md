# Overview

There are three main types of components in the Suji application:
1. the game logic components
2. the Drawer classes
3. the controller classes that mediate between the above two

Clearly, the above three classes fall quite nicely into a Model-View-Controller architecture, as such the application has adopted the MVC pattern as it's primary architecture. Currently, the models are contained in the `logic` package,
the views in the `ui.drawer` package and the controllers in the `ui.controller` package.

# Dependency View

The below diagram shows the dependencies between some of the most important classes in the application.

![](http://www.plantuml.com/plantuml/svg/RP112i8m44NtSufS83SGiQrOzmgk1pE8q4vWZ7fzRLgJIUhslxpXvpStuc1QZ-8wpq7yC9104zCUHpeYkvnqo2zyABmNV2Tw2fxB9Dujaaaw2z5FkNh9Vd-uo3sKDa1LpjXjqMo5ltpf-G-frZ0_CnjhY-ugrX_8PZoaZGff2sgekskKMeDwaOouMGsMzLPnsh4cyw8xOlSSFm00)