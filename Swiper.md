The Swiper control is meant to be a lightweight, easy to use, good looking image carousel control. Switch image by swiping left or right.

# Feature list

* Supply images as a list of URL
* Async downloading and caching of images
* The control exposes a command that tells you when you're close to the end of images to display, allowing you to lazy load more images.

# How to use

**Download using nuget** 

Install the package Flipper.Forms (https://www.nuget.org/packages/Flipper.Forms)

**Reference the control namespace in Xaml page header**

`xmlns:flipper="clr-namespace:Flipper.Controls;assembly=Flipper"`

**Add the control and set the Source property to a collection of strings (representing image URLs)**

`<flipper:Swiper Source="{Binding Items}" />`

# Sample application

A sample application is included in the source that shows off the different features. It automatically lazy loads five new images when the end is reached. It also supports setting a starting point index/url and randomly selecting images based on url or index.