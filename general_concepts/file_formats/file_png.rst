.. meta::
   :description:
        The Portable Network Graphics file format in Krita.

.. metadata-placeholder

   :authors: - Wolthera van Hövell tot Westerflier <griffinvalley@gmail.com>
             - Halla Rempt
   :license: GNU free documentation license 1.3 or later.

.. index:: *.png, PNG, portable network graphics

.. _file_png:

======
\*.png
======

``.png``, or Portable Network Graphics, is a modern alternative to :ref:`file_gif` and with that and :ref:`file_jpg` it makes up the three main formats that are widely supported on the internet.

PNG is a :ref:`lossless <lossless_compression>` file format, which means that it is able to maintain all the colors of your image perfectly. It does so at the cost of the file size being big, and therefore it is recommended to try :ref:`file_jpg` for images with a lot of gradients and different colors. Grayscale images will do better in PNG as well as images with a lot of text and sharp contrasts, like comics.

Like :ref:`file_gif`, PNG can support indexed color and, from the Third Edition, PNG supports animation. Unlike :ref:`file_gif`, this supports full alpha transparency and is not limited to 256 colors. Animated PNG is supported in all major browsers.


Save as Indexed PNG, if possible.
    Save the image as an indexed PNG instead of a full-color PNG. Can only work on images with few enough colors.
Interlacing
    Enable interlacing. This will affect how the image looks when it's partially loaded over the internet.
Force Convert to sRGB
    Convert to sRGB before exporting.
Save Color Space Information
    Whether to save any colorspace information at all. With this option unchecked, Krita will not store ICC profiles, CICP information nor the extra PNG chroma and gamma chunks.
    
    .. versionchanged:: 6.1
    
        Previous versions would always save color information, with the exception of sRGB. This toggle replaces :guilabel:`Embed sRGB profile`.
    
    Save CICP if possible
        Whether to save CICP values instead of an ICC profile. Required for HDR.
    Convert floating point
        How to convert a linear floating point HDR image to png. This will also save a CICP chunk.
    Save Extra Color Chunks
        Whether to save the sRGB, Gamma and Chroma chunks into the PNG file.
Store alpha channel (transparency)
    Whether to save with transparency.
Store metadata
    This stores description data in the description chunks.
Sign with Author Data
    Saves authoring data in the author chunks.
Force Convert to 8 bits/channel
    PNG can be saved as either 16bit or 8bit. Krita will guess which one you wanted based on the bit depth of the original image.
Transparent Color
    The color used to fill in transparent pixels when :guilabel:`Store alpha channel (transparency)` is disabled.
