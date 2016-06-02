

### **# Statistics : Things learnt**

** Definitions : 
* equal interval
* logarithmic scale
* discrete
* continuous
Note : equal interval and discrete scales, where all of the values are numbers.
ordinal
* Variance
* Standard deviation : Square root of variance
***

    import matplotlib.pyplot as plt
    from scipy.stats import kurtosis
    import numpy
    import pandas


    plt.plot(x,y)
    plt.hist(student_scores)
    plt.show()
    plt.axvline(variable, color="b") //blue line


    new_list = [list_2.index(val) for val in list_1]
    a1 = numpy.median(val)
    df.shape // how big is the df
    df.dropna() // any row with missing values will be removed
    df.dropna(subset=["a", "b"])//drop rows if any certain column values are missing
    df.fillna(df[col].median())//we want to fill with the median of the column
    df.loc[df["Sex"] == "male", "Sex"] = 0 // Replace all occurances of male with 0
    df.loc[df["Sex"] == "female", "Sex"] = 1 //Replace all occurances of female with 1
    df["Embarked"].unique()


***
* If we subtract the mean of a set of numbers from each of the numbers, the differences will always add up to zero.
* Variance tells us how "spread out" the data is around the mean.We calculate variance by subtracting every value from the mean, squaring the results, and averaging them.
* A commonly used way to refer to how far data points are from the mean is called standard deviation.
    
      
