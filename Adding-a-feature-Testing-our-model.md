# Adding a feature

We made it as easy as possible to add features to the model, nevertheless there's still some work to do.

"""
When adding features:
    -add a signal class attributes
    -add a new 'features.append(newFeature)' line to getFeatures()
    -re run saveSignalFeatures() to make a new harcoded_features.csv
"""

## The Signal Class

As is explained in [Feature Extraction](https://github.com/samyachour/EKG_Analysis/wiki/Feature-Extraction), we initialize signal objects to pass into functions.

If you have a new feature, make sure to implement it's base information as an attribute in the Signal Class init function. A good example of this is having an attribute for the indices of R peaks and subsequent RR Intervals,

        self.RPeaks = wave.getRPeaks(self.data, sampling_rate=self.sampling_rate)
        self.RRintervals = wave.interval(self.RPeaks)

but not storing the variance or mean RR interval in the object, because we only use it once in the feature extraction function:

    features.append(np.var(sig.RRintervals))

Basically, if you have a new feautre and it acts as the basis for other features, add it to the signal object. Otherwise read on!

## The getFeatures() function

The [getFeatures()](https://github.com/samyachour/EKG_Analysis/blob/master/model.py#L159) function is pretty simple. There's a list of features and we just keep adding to it. Later on each returned list is added as a row in the matrix.

    def getFeatures(sig):
    
        features = [sig.name]

        features += list(sig.RRbinsN)
        features.append(np.var(sig.RRintervals))

When you want to add a feature, simply add it to the features list in this function. Then...

## The saveSignalFeatures() function

The [saveSignalFeatures()](https://github.com/samyachour/EKG_Analysis/blob/master/model.py#L206) function is meant to hardcode all the features for every signal so we don't have to re-derive them every time we run our model.

When you add a feature to the getFeatures(), you need to re run this function to create a new [harcoded_features.csv](https://github.com/samyachour/EKG_Analysis/blob/master/hardcoded_features.csv).

You'll see that when we want to run our [feature_extract()](https://github.com/samyachour/EKG_Analysis/blob/master/model.py#L235) we call the getFeaturesHardcoded() function which uses the csv instead of initializing a new signal object for every record.

## You're Done!
Do these 3 things and you're good to go!

# Testing our model