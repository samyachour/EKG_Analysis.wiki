Installation is pretty simple. Fork our repo, and open in an editor of your choice (I reccommend [Spyder](https://pythonhosted.org/spyder/)).

Download the training data data from the [Physionet Challenge](https://physionet.org/challenge/2017/) page, and place it in a folder in the same directory as your repo folder called "Physionet_Challenge". If that's a confusing explanantion, just organize the training data so [this function](https://github.com/samyachour/EKG_Analysis/blob/master/wave.py#L348) can find it.

Our repo has a few different requirements. Make sure the following libraries are up to date:

| Technology        | Version           |
| -------------     |:-------------:|
| Python          | 3.x |
| R         | 3.x      |
| Numpy     | 1.12      |
| Pandas     | 0.19      |
| [Biosppy](https://pypi.python.org/pypi/biosppy/0.4.0)     | 0.40      |
| Scipy     | 0.19      |
| Matplotlib     | 1.5.3      |
| [Pywavelets](https://pywavelets.readthedocs.io)     | 0.5.2      |
| [RPy2](https://github.com/samyachour/EKG_Analysis) (optional) | 2.8.4 |