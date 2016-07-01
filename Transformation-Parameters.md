Some additional information on transformation parameters can be found at [Caffe's website](http://caffe.berkeleyvision.org/tutorial/data.html).

So there are 5 keys in default at this scope:

+ `scale`
+ `mirror`: a boolean value
+ `corp_size`
+ `mean_file`
+ `mean_value`: return a list.

These file values define the data layer.
The mean files are coded in `.binaryproto` format, but still follow this rule.