# Overview

There are three main types of components in the Suji application:
1. the game logic components
2. the Drawer classes
3. the controller classes that mediate between the above two

Clearly, the above three classes fall quite nicely into a Model-View-Controller architecture, as such the application has adopted the MVC pattern as it's primary architecture. Currently, the models are contained in the `logic` package,
the views in the `ui.drawer` package and the controllers in the `ui.controller` package.

# Component Diagram

![](http://www.plantuml.com/plantuml/svg/TP4zRiGW48LxJZ5ovOOBf8sopbQ9vDqgIe7iWI3PO07UtTm-_DeuKJeUysRUnp3eUT4AbOEFlZl1EpCMpISm2rRmf8XK3Wrd0q8JF1sRyM8Gc-mg-hUlTqOgKLn94RAD1RekzD1VbOmKNuwsTUEmavxaXD1_MuTpHEMsphxWmm7tbXWT3eHm2tJKTqNtYV04asPZCeIwnscZyXNBRfXRgzn02gzCZLFUaV0NMTS4qNTMo-gQuegALFxCqzORs92Cdi6lyEYFVF_CIliwq3iTHnmUS0tBFHVG-8HLrkJPKCXNBrFQAii2zpkomMIugbI5ldKzF6kbS71IgnYgnU77WYFkxENcEsoJBMcKFvJexUvFSgdy0000)