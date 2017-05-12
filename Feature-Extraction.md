The clinical members of our group determined the relevant features for Atrial Fibrillation: R Peaks and P Waves. The rest of the features can be derived from this information.

## Signal Object

We defined a signal class that has one init function to create signal objects. This way we don't need to keep passing in the relevant attributes to all our feature extraction functions, we can just pass around a signal object (Hooray OOP!).

`    
    def __init__(self,
                 name,
                 data,
                 rr_bin_range=(234.85163198115271, 276.41687146297062),
                 p_height_range=(1.4044214049249117, 1.6578494444983445),
                 pp_bin_range=(231.13977553262845, 280.31128124840563),
                 pr_bin_range=(33.895661115441065, 52.440635275728425)
                ):
        """
        Return a Signal object whose record name is *name*,
        signal data is *data*,
        RRInterval bin range is *mid_bin_range*
        """
        self.name = name
        self.sampling_rate = 300. # 300 hz
        self.sampleFreq = 1/300

        # self.data = wave.discardNoise(data) # optimize this
        self.data = wave.filterSignalBios(data)
        # self.data = data

        self.RPeaks = wave.getRPeaks(self.data, sampling_rate=self.sampling_rate)
        if np.mean([self.data[i] for i in self.RPeaks]) < 0: # signal is inverted
            self.data = -self.data

        self.baseline = wave.getBaseline(self)

        self.RRintervals = wave.interval(self.RPeaks)
        self.RRbinsN = wave.interval_bin(self.RRintervals, rr_bin_range)
`