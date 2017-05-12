Contributions to this repo will probably fall into one of three categories:
1. A new feature, added to [wave.py](https://github.com/samyachour/EKG_Analysis/blob/master/wave.py)
2. A new model/configuration for our existing model, added to [model.py](https://github.com/samyachour/EKG_Analysis/blob/master/model.py)
3. Structural edits or helper functions, added anywhere.

Before you start contributing, head over to the [installation](https://github.com/samyachour/EKG_Analysis/wiki/Installation) page and run through those instructions.

## Making a contribution

As is standard, you can fork our repo and make a pull request.

If it's a feature/model addition:
* Include documentation for your changes (in the [numpy/scipy format](http://stackoverflow.com/questions/24555327/how-can-i-produce-a-numpy-like-documentation))
* In the pull request, run the system code with your new feature/model addition and show the new and improved F1 score
* If you added a feature, make sure the new hardcoded_features.csv has no Nan's. If it does, document the record label and add it to the comments of the PR.

If it's a structural change:
* Make sure it _simplifies_ our codebase. We want to be doing more with less.
* In your PR, justify the changes
