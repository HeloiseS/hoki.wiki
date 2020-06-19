## The `release` branch


### Where is the Master branch?

The `hoki` team is making a conscious effort to do away with historically problematic terminology [[1]](https://insights.dice.com/2020/06/16/developers-debate-deleting-master-slave-code-terminology/) so we replaced the _"Master branch"_ terminology with _"Release branch"_.
***

The `release` branch is gold and will, from v1.6 onwards, solely contain the released versions of `hoki` (note that v1.5 is the transition to this new workflow and there will be differences between the pypi release and the `release` branch). 

It is protected and any pull requests made to the `release` branch must be approved by the Code Owner

## The `dev*` branches
The development branches are **created from `release`** and centralise the addition or modification of features for future releases. 
Multiple `dev` branches can be created for different releases with naming convention `devX.Y` where X and Y are integers and X.Y corresponds to the future release version.
Having multiple `dev` branches allows features to be developed and put together on a single branch at a slower pace without messing up the next release.

## The feature branches
New features or significant code modifications should be done on their own branch. **One feature == one branch.** (And be careful you are working on the right branch!). 
Feature branches should be created **from the relevant `dev`` branch** and merged **back to the same `dev` branch**. 


***
Here is a visual summary of the workflow we aim towards

<img src="https://github.com/HeloiseS/hoki/blob/release/workflow.png" height="500">

