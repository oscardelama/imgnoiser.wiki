The *imgnoiser* (IMaGe NOISE R) package contains tools supporting the measurement, analysis and characterization of raw image noise from digital CMOS sensor cameras. The aim of the package is automatize as possible mot of those procedures so you can focus in the interpretation and analysis of it results.

The *imgnoiser* package is developed using classes, which means its usage is slightly different to other R package, but I am sure you will find it is more convenient. You will read more details about this in the following *wiki* pages. However as a fast introduction, lets say you have to first create an instance of a package class with the *new* function:

     my.object <- vvm$new(<your creation parameters>)

Then from now on, the created class instance (also called *class object* or just *object*), will carry inside itself all the information achieved during its usage. For example, lets suppose you have processed some image samples, obtained some statistics about them, and want to fit a linear model over those statistics. In this case `my.object` already *contains* the image samples statistics and you can fit the model just using:

    my.object$fit.model(<your fitting parameters>)

The point here is, you don't have to keep a R variable holding the image statistics. That information is *inside* `my.object`, so you can just trigger the `fit.model()` function, and also the result of the model fitting, is now is also inside the object. Again, you don't need to keep it in other R variable.