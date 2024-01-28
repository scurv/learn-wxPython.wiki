Welcome to the learn-wxPython wiki! This is where my dyslexic adhd butt is going to take notes to learn a thing.
Descriptions here will be from the help() from the wx module. 


***

# Modules included in wxPython

***

## adv
> Help on module wx.adv in wx:
>
> NAME
>     wx.adv
>
> DESCRIPTION
>     The wx.adv module contains classes which are more advanced and/or less
>     commonly used than those in the core namespace. They are provided in a
>     separate module to help reduce overhead and dependencies for those
>     applications which do not need any of these classes.

***
***

## aui
>Help on module wx.aui in wx:
>
> NAME
>    wx.aui
> DESCRIPTION
> wx.aui provides a set of classes for implementing an "Advanced User Interface".
> More specifically, these classes enable to you present some of your application in
> floating or dockable panels, notebooks with floatable tabs, etc.
> There is also a pure-python implementation of these classes available in the
> wx.lib.agw.aui package.

***
***
## core
> The classes in this module are the most commonly used classes for wxPython,
> which is why they have been made visible in the core wx namespace.
> Everything you need for building typical GUI applications is here.

***
***
## dataview

> Help on module wx.dataview in wx:
>
> NAME
>     wx.dataview
>
> DESCRIPTION
>     The classes in this module provide views and data models for viewing tabular
>     or hierarchical data in a more advanced way than what is provided by classes
>     such as :ref:wx.ListCtrl, :ref:wx.TreeCtr`, etc.
***
***

## glcanvas

> Help on module wx.glcanvas in wx:
>
> NAME
>     wx.glcanvas - These classes enable viewing and interacting with an OpenGL context in a wx.Window.


***
***
## grid
> Help on module wx.grid in wx:

> NAME
>     wx.grid
>
> DESCRIPTION
>     The Grid and related classes in this module provide functionality similar to a
>     spreadsheet, where the application can display rows and columns of data of
>     various types, which the user can edit and otherwise interact with.
***
***
## html
> Help on module wx.html in wx:
>
> NAME
>     wx.html
>
> DESCRIPTION
>     This module contains a widget class and supporting classes for a generic HTML
>     renderer.  It supports only a subset of the HTML standards, and no Javascript
>     or CSS, but it is relatively lightweight and has no platform dependencies.  It
>     is suitable for displaying simple HTML documents, such as the application's
>     documentation or built-in help pages.
>
      **note:: Due to some internal dynamic initialization in wxWidgets, this**
      **module should be imported **before** the :class:wx.App object is created.******


***
***


## html2
> Help on module wx.html2 in wx:

> NAME
>     wx.html2

> DESCRIPTION
>     The wx.html2 module includes a widget class and supporting classes that
>     wraps native browser components on the system, therefore providing a fully
>     featured HTML rendering component including the latest HTML, Javascript and
>     CSS standards. Since platform-specific back-ends are used (Microsoft Trident,
>     WebKit webView, etc.) there will be some difference in ability and behaviors,
>     but these classes will minimize those differences as much as possible.

***
***
## lib
> pure-Python library of widgets
***
***
## media
> The wx.media module provides a widget class that allows displaying various
> types of media, such as video and audio files and streaming, using native
> system components.  The wxWidgets media classes are an optional part of the
> build so it may not always be available on your build of wxPython.
***
***


## msw
>This module contains a few classes that are only available on Windows.
***
***
## propgrid
>PropertyGrid and related classes for editing a grid of name/value pairs.
***
***
## py
> Help on package wx.py in wx:
>
> NAME
>     wx.py - The py package, formerly the PyCrust package.
***
***
## richtext
> Help on module wx.richtext in wx:
>
> NAME
>     wx.richtext
>
> DESCRIPTION
>     The :class:`RichTextCtrl` is a generic, ground-up implementation of a rich
>     text control capable of showing multiple text styles and images.  This module
>     contains the control and many supporting classes needed for using the features
>     of the :class:`RichTextCtrl`.
    
_**    .. note:: Due to some internal dynamic initialization in wxWidgets, this**_
              _**module should be imported **before** the :class:`wx.App` object is**_
              _**created.**_

***
***
## stc
> """
> The :ref:`wx.stc.StyledTextCrtl` class provided by this module is a text widget
> primarily intended for use as a syntax highlighting source code editor.  It is
> based on the popular Scintilla widget.
> """
***
***
> ## svg
> Help on package wx.svg in wx:

> NAME
>     wx.svg

> DESCRIPTION
>     The classes in this package facilitate the parsing, normalizing, drawing and
>     rasterizing of Scalable Vector Graphics (SVG) images. The primary interface to
>     this functionality is via the :class:`wx.svg.SVGimage` class, which provides
>     various integrations with wxPython. It, in turn, uses a set of wrappers around
>     the NanoSVG library (https://github.com/memononen/nanosvg) to do the low-level
>     work. There are a few features defined in the SVG spec that are not supported,
>     but all the commonly used ones seem to be there.
***
***
## tools
> Help on package wx.tools in wx:
>
> NAME
>     wx.tools - Some useful tools and utilities for wxPython.
>
> PACKAGE CONTENTS
>     dbg
>     genaxmodule
>     helpviewer
>     img2img
>     img2png
>     img2py
>     img2xpm
>     pywxrc
>     wxget
>     wxget_docs_demo
***
***
## xml
>Some simple XML classes for use with XRC
***
***
## xrc
>Classes for loading widgets and layout from XML
***
***
