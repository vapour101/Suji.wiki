# Overview

There are three main types of components in the Suji application:
1. the game logic components
2. the Drawer classes
3. the controller classes that mediate between the above two

Clearly, the above three classes fall quite nicely into a Model-View-Controller architecture, as such the application has adopted the MVC pattern as it's primary architecture. Currently, the models are contained in the `logic` package,
the views in the `ui.drawer` package and the controllers in the `ui.controller` package.

# Component Diagram

![](http://www.plantuml.com/plantuml/svg/PLAxSeGm3Epz5Heg6duWxLsEN9NCSAaoAJmWY6V0Pcp39NyVFx61JlAkj2l9hPXcmP5h-6hg6tnGgL1-0rMWXjvdX76DigSjGc4vDPtm8H6Bm8hvaTTeoVWGMJuZP6iBrJ9Nk_eCacpuqLMP5xR9wOsD2CsVqZWvgxtAjH_ugw4t52Tj0q9w1LKddhnA7U45Ha4xJx2uiLEwp22AhXXACrth5DuexyQmey4yX3ntu7XtFY-wY2oNdJYlg-ch70bTIBAEmN6PxsWpBSK4PibxlfiWgUqmlz7TV5gSMupO6rOminl-qnxc7WTmuoyidoWGujIBIRsFXSNbfpUosGosCoWJVQyRk0ZEiTLCS2SgXjsrBUEuIqFnhKmGfRUtat92ZgU-IleCb-vSc0jVA5-frsjTI3ndEvjVehqOCp-LRx3zzhx2OFOnBQWCm3y0)

# Deployment Diagram

![](../diagrams/DeploymentDiagram.png)