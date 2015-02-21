The *vvm* acronym stands for "Variance versus Mean" and refers to a
technique to study and profile the noise in digital camera raw images.

The *variance* and the *mean* of the pixel values from raw image samples
at different exposition levels have a known relationship, which is
useful to profile a camera sensor noise response and to compute some
sensor noise performance characteristic values.

In the code examples, the function output is presented prefixed by `#>`,
while a single `#` represents real (user) comments.

- - - - 
Table of Contents
-----------------
- [The *vvm* Technique](#the-vvm-technique)
- [Input Data for the *vvm* Class](#input-data-for-the-vvm-class)
- [Creating a *vvm* Instance](#creating-a-vvm-instance)
- [Digesting the Image Samples](#digesting-the-image-samples)
- [Getting the Computed Values](#getting-the-computed-values)
    * [Variance Result](#variance-result)
    * [Covariance Result](#covariance-result)
- [Usage of other *vvm* functions](#other-vvm-functions)
- [Summary of *vvm* Components](#summary-of-vvm-components)

- - - - 

The *vvm* Technique
===================

The *variance* and the *mean* of the pixel values from raw image
samples, coming from photographs of a uniformly lit plain surface, have
a quadratic relationship when the *Variance* is expressed as a function
of the *Mean*.

In this relationship, the quadratic term is caused by the PRNU (pixel
response non uniformity). The PRNU term means that every sensor
photosite, even when exposed to exactly the same light intensity, does
not have exactly the same response, producing different pixel values
causing image noise.

The linear term in the *Variance Versus Mean* (`vvm`) relationship is
mainly caused by the *Photon Shot Noise*, and the intercept or constant
term is caused by the *Read Noise*.

Knowing this *Variance Versus Mean* relationship, we can build a
regression between them to have a profile of the camera noise, and
compute some features that characterize the noise performance of a
camera sensor.

Without the proper tools, the application of this technique is labor
intensive, slow and error prone. The `vvm` class contains well suited
functions to automatize the process and make it easy to apply over a
large set of samples.

The theoretical basis of this approach is explained in the article [*"A
Simple DSLR Camera Sensor Noise
Model"*](http://www.odelama.com/photo/A-Simple-DSLR-Camera-Sensor-Noise-Model/#VVM-theo),
while the [*"Use of Linear Regressions to Model Camera Sensor
Noise"*](http://www.odelama.com/photo/Use-of-Linear-Regressions-to-Model-Camera-Sensor-Noise/#vvm-app)
describes the practical application of that model. The article
[*"Handling Heteroscedastic Data from Camera Sensor
Noise"*](http://www.odelama.com/data-analysis/Handling-Heteroscedastic-Data-from-Camera-Sensor-Noise/#h-solve-hetero)
explains how to handle the heteroscedasticity that appears in the
*Variance Versus Mean* relationship.

Input data for the *vvm* Class
==============================

The input for the `vvm` class are the image sample files coming from raw
photo files taken at different exposition levels. In the vignette
["collecting image samples"](collecting-image-samples.html) you will
find more details about how to prepare those image samples.

The supported file name extensions are '.fit' or '.fits' for the 
['FITS'](href{http://fits.gsfc.nasa.gov/) format or '.pgm' for the 
['PGM'](http://netpbm.sourceforge.net/doc/pgm.html) format. 
The letter case is irrelevant for the file name extension.

Creating a *vvm* Instance
=========================

To use of the `vvm` class, and in general any other class in the
package, we need first to create an instance of the class, which is done
calling the `vvm$new()` function. This function name --for instance
creation-- is standardized; by default, every class contains this function. For
example, there are the `vvm$new()` and `hvdvvm$new()` functions.

The return value of this `new()` function is what is called a class
instance object. This way the output of the `vvm$new()` function is a
`vvm` instance object or just an *object* for short.

Once we have an object of the class, we can access to the class
functions and variables through that particular object. For example:

```R
  # Create an 'vvm' instance object and save it in the 'my.vvm.object' variable
  my.vvm <- vvm.new()
  # Starting from here we access to all the class functions and variables using the
  # instance object:
  my.vvm$digest('crop_', 40)
```

Of course, we can create many instance objects, for the processing of the same
or different image samples.

We will create and save an instance of the `vvm` class assuming our
image samples have the RGGB pattern for the layout of the photosites
color filters. You can get detailed information about the `vvm$new()`
function parameters with the command:

```R
  help('vvm$new')
```

We will save our instance object in the `my.vvm` variable.

```R
  my.vvm <- vvm$new(has.RGGB.pattern = TRUE)
```

If we *print* this variable, we will get a list of its components, helping us 
to remember what we can do with the object. 

```R
my.vvm
#> <vvm>
#>   function:
#>     digest()
#>     digest.rgb()
#>     exists.model()
#>     fit.model()
#>     get.model()
#>     get.model.predictions()
#>     initialize()
#>     plot()
#>     print()
#>     print.model.summary()
#>     remove.model()
#>   variable:
#>     channel.labels
#>     cov.df
#>     green.channels
#>     merged.var.cov.df
#>     model.list
#>     RGGB.indices
#>     var.df
#>     wide.var.df
```

Notice in the above list, there are some components listed as "variables", technically 
they are "active bindings", but as they behave like variables we call them that way.

For example, the `vvm` class includes the `var.df` variable containing a data frame with noise information. As usual, we can access to that component through the class object, `my.var` in our examples. As any R variable, we can 'read' the value in the object-variable to pass it to other functions, to other variable or in a expression:

    some_var <- my.vvm$var.df
    some_result <- some_function(..., my.vvm$var.df)

In the `imgnoiser` package most of those variables are read-only. However, technically its is possible to write or set values on them, eventually we might end up having some of them.

    my.vvm$some.variable <- some_value


Digesting the Image Samples
===========================

The function that reads and processes the image samples in the `vvm` class
is called `digest()`. We must feed that function with a sequence of
image samples, prepared as described in the section [*"Input data for
the vvm Procedure"*](#input-data-for-the-vvm-class).

For this example, we have image samples named {`crop_1.fit`, `crop_2.fit`, ... `crop_240.fit`} in a folder called 'samples'. 

The `vvm$digest()` function will receive arguments specifying that set of samples. The `file.name.from` and `file.name.to` parameters are for the alphabetical range of the images file names in a given folder. In this example `crop_1` and `crop_240`, respectively. Notice these arguments are for the base names, i.e. excluding the path and the name extension, which are specified with the `path.to.files` and the `file.name.ext` parameters.

The file sequence may contain gaps, and the letter case is relevant. All the files found in the given folder within the given range will be processed by the `digest()` function. 

If you have a set of sample file names not meeting these conditions, you can call the `vvm$digest()` function using as argument for the `file.name.from` parameter a vector containing explicitly the sample file names. The package functions `select.file.range` and `file.name.seq` can help you to build that vector.

When the `show.progress` option is `TRUE` --as it is by default-- a
progress bar will appear showing you how much of the process was already
done. If that option is `FALSE`, as we will use for this example, at the
end of the processing, the function will print a message about how many
image samples were processed.

```R
    # Turn off the progress bar
    imgnoiser.option('show.progress', FALSE)
    # The image files are in the './samples/' folder
    my.vvm$digest('crop_', 240, './samples/')
    #> 240 image samples were successfully processed.
```

Getting the Computed Values
===========================

The `vvm$digest()` function computes and saves *variance* and
*covariance* information from the photosites values in the image
samples.

Variance Result
---------------

We can get the resulting *variance* reading the `vvm$var.df` variable.

```R
    # Get the computed variance
    head(my.vvm$var.df)
```

<table>
<caption><strong>Variance and Mean results</strong></caption>
<thead>
<tr class="header">
<th align="center">pict</th>
<th align="center">channel</th>
<th align="center">mean</th>
<th align="center">var</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Red</td>
<td align="center">6733</td>
<td align="center">3838</td>
</tr>
<tr class="even">
<td align="center">crop_1.fit</td>
<td align="center">Green R</td>
<td align="center">14967</td>
<td align="center">7394</td>
</tr>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Green B</td>
<td align="center">15018</td>
<td align="center">7472</td>
</tr>
<tr class="even">
<td align="center">crop_1.fit</td>
<td align="center">Blue</td>
<td align="center">12258</td>
<td align="center">6801</td>
</tr>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Green Avg</td>
<td align="center">14992</td>
<td align="center">7639</td>
</tr>
<tr class="even">
<td align="center">crop_2.fit</td>
<td align="center">Red</td>
<td align="center">6590</td>
<td align="center">3450</td>
</tr>
</tbody>
</table>

The `pict`column shows the name of the image sample file.

Notice by the `channel` factor how the procedure has computed
independently the `mean` and `var` variables for each of the channels in
each pair of samples. There is also data for a *synthetic* "green
average" channel, with label `Green Avg`.

This is a convenience channel averaging both green channels: the `mean`
of this *synthetic* channel is the mean of the average pixel value
considering both green channels as a single whole, and the `var` is the
variance of both green channels --also-- computed as a single whole.

Now we can plot the data showing the relationship between the `var` and
the `mean` variables for each `channel`.

```R
    # Plot the data in the standard model
    my.vvm$plot()
```

![the standard model](https://github.com/oscardelama/imgnoiser/blob/master/wiki-docs/vvm-introduction/img-1.png)

You can notice a slight quadratic pattern in the plot showing the
relationship between the pixel variance and mean. We will see later the
use of the plot function in more detail.

Covariance Result
-----------------

The `vvm$digest()` function also computes the *covariance* between each
pair of channels in the image samples. We get that *covariance* data
reading the `vvm$cov.df` variable.

In the following data frame, the columns `chan.a` and `chan.b` show the
channels whose *covariance* is shown in the `cov` column. All the other
columns have the same meaning as in the *variance* data in the
`vvm$var.df` variable we saw above.

```R
    # Get the computed covariance
    head(my.vvm$cov.df)
```

<table>
<caption><strong>Covariance result</strong></caption>
<thead>
<tr class="header">
<th align="center">pict</th>
<th align="center">chan.a</th>
<th align="center">chan.b</th>
<th align="center">cov</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Red</td>
<td align="center">Green R</td>
<td align="center">147.6</td>
</tr>
<tr class="even">
<td align="center">crop_1.fit</td>
<td align="center">Red</td>
<td align="center">Green B</td>
<td align="center">326.5</td>
</tr>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Red</td>
<td align="center">Blue</td>
<td align="center">-178.0</td>
</tr>
<tr class="even">
<td align="center">crop_1.fit</td>
<td align="center">Red</td>
<td align="center">Green Avg</td>
<td align="center">237.0</td>
</tr>
<tr class="odd">
<td align="center">crop_1.fit</td>
<td align="center">Green R</td>
<td align="center">Green B</td>
<td align="center">206.0</td>
</tr>
<tr class="even">
<td align="center">crop_1.fit</td>
<td align="center">Green R</td>
<td align="center">Blue</td>
<td align="center">662.6</td>
</tr>
</tbody>
</table>

Other *vvm* functions
=====================

There are more `vvm` class functions you can call from your class
object, they are introduced in the [*"hvdvm and vvm Class Usage"*
vignette](hvdvm-and-vvm-usage.html).

Summary of vvm Components
============================

You can get this summary issuing the R command `help('vvm')`. However,
the format in that help is not as easy to read like this one.

new()
---

Create a new instance of the vvm class.

```R
new(
  channel.labels   = imgnoiser.option("channel.labels"),
  green.channels   = imgnoiser.option("green.channels"),
  has.RGGB.pattern = imgnoiser.option("has.RGGB.pattern"),
  avg.green.label  = imgnoiser.option("avg.green.channel.label")
)
```

digest()
------

Compute and collect statistics from the raw images files.

```R
digest(
  file.name.from = stop("The 'file.name.from' argument is missing."),
  file.name.to   = stop("The 'file.name.to' argument is missing."),
  file.path      = './',
  file.name.ext  = '.pgm',
  min.raw        = 0,
  max.raw        = Inf
)
```

## digest.as.rgb() ##

Compute and collect statistics from RGB images obtained converting the raw image samples.

```R
digest.as.rgb(
  file.name.from  = stop("The 'file.name.from' argument is missing."),
  file.name.to    = stop("The 'file.name.to' argument is missing."),
  file.path       = './',
  file.name.ext   = '.pgm',
  min.raw         = 0,
  max.raw         = Inf,
  is.neutral      = FALSE,
  map.to.rgb      = stop("The 'map.to.rgb' argument is missing."),
  rgb.scale       = 255,
  rgb.labels      = imgnoiser.option('rgb.labels'),
  use.camera.tc   = TRUE,
  target.tc       = imgnoiser.option('tone.curve.id')
)
```

## digest.from.rgb() ##

Compute and collect statistics from RGB images.

```R
digest.from.rgb(
  file.name.from  = stop("The 'file.name.from' argument is missing."),
  file.name.to    = stop("The 'file.name.to' argument is missing."),
  file.path       = './',
  file.name.ext   = '.tif',
  rgb.labels      = imgnoiser.option('rgb.labels'),
  file.scale      = 1,
  rgb.scale       = 255
)
```

append.from()
--------------

Append the data collected with other vvm instance object.

```R
append.from = function(
  vvm.obj = stop("Missing 'vvm.obj' argument.")
)
```

var.df
------

Get the resulting noise variance data.

```R
var.df
```

cov.df
------

Get the resulting noise covariance data.

```R
cov.df
```

merged.var.cov.df
------------------

Get the resulting noise variance and covariance merged data.

```R
merged.var.cov.df
```
wide.var.df 
-----------

Get the resulting noise variance data in a wide format.

```R
wide.var.df
```

channel.labels
--------------

Get the channel labels.

```R
channel.labels
```

green.channels
--------------

Get the green channels indices.

```R
green.channels
```

fit.model()
---------

Fit a model to the noise data.

```R
fit.model(
  model.name      = imgnoiser.option("fit.model.name"),
  model.family    = imgnoiser.option("fit.model.family"),
  degree          = 2L,
  formula         = NULL,
  conf.level      = imgnoiser.option('conf.level')
  model.data.name = imgnoiser.option("fit.model.data"),
  ...
)
```

print.model.summary()
-------------------

Print a fitted model summary.

```R
print.model.summary(
  model.name = imgnoiser.option("fit.model.name"),
  select     = NULL,
  ...
)
```

get.model.predictions()
---------------------

Get the values predicted by a fitted model.

```R
get.model.predictions(
  model.name = imgnoiser.option('fit.model.name'),
  x          = NULL,
  select     = NULL,
  conf.level = NULL,
  ...
)
```

get.model()
---------

Get a fitted model object.

```R
get.model(
  model.name = imgnoiser.option("fit.model.name"),
  select = NULL
)
```

exists.model()
------------

Find if a model with a given name has already been fitted.

```R
exists.model(
  model.name = imgnoiser.option("fit.model.name")
)
```

model.list
-----------

Get a list with the fitted models.

```R
model.list
```

remove.model()
------------

Remove a fitted model.

```R
remove.model(
  model.name = stop("A model name argument is required.")
)
```

plot()
----

Plot a fitted model and its source data.

```R
plot(
  model.name = FALSE,
  obs        = TRUE,
  print      = TRUE,
  fit        = FALSE,
  pred.int   = FALSE,
  x          = NULL,
  y          = NULL,
  tlab       = NULL,
  slab       = NULL,
  xlab       = NULL,
  ylab       = NULL,
  xlim       = NULL,
  ylim       = NULL,
  with       = NULL,
  warnings   = FALSE
)
```

&crarr;