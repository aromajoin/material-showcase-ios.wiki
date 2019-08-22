## Frequently Asked Questions

1. How to show a view inside a table view cell?  
[Please check the instruction at the final comment in this issue thread.](https://github.com/aromajoin/material-showcase-ios/issues/83)  
2. Cannot set the `showcase.backgroundPromptColor`?  
Based on [SamMcNeilly's answer here](https://github.com/aromajoin/material-showcase-ios/issues/101#issuecomment-500886489), please set the `showcase.backgroundPromptColor` **after** calling `showcase.setTargetView()`.
3. How to remove the ripple animation?  
Please set `showCase.targetHolderRadius = 0`.