.. meta::
   :description:
        Overview of the color filters.

.. metadata-placeholder

   :authors: - Wolthera van Hövell tot Westerflier <griffinvalley@gmail.com>
             - Raghavendra Kamath <raghavendr.raghu@gmail.com>
   :license: GNU free documentation license 1.3 or later.

.. index:: Filters
.. _color_filters:

=====
Color
=====

Similar to the Adjust filters, the color filters are image wide color operations.

.. index:: ! Color to Alpha
.. _filter_color_to_alpha:

Color to Alpha
--------------

This filter allows you to make one single color transparent (alpha). By default when you run this filter white is selected, you can choose a color that you want to make transparent from the color selector.

.. image:: /images/filters/Color-to-alpha.png

The Threshold indicates how much other colors will be considered mixture of the removed color and non-removed colors.
For example, with threshold set to 255, and the removed color set to white, a 50% gray will be considered a mixture of black+white, and thus transformed in a 50% transparent black.

.. image:: /images/filters/Krita-color-to-alpha.png
   :align: center

This filter is really useful in separating line art from the white background.

.. _fast_color_overlay:

Fast Color Overlay
------------------

.. figure:: /images/filters/fast-color-overlay-example.png

   Left: original sketch. Center: Sketch with :guilabel:`Fast Color Overlay` filter and :guilabel:`Normal` blending, Right: Sketch with :guilabel:`Fast Color Overlay` filter and :guilabel:`Tint` blending.

.. versionadded:: 5.3

Tints an image with a single color. It is similar to :ref:`hsv_adjustment` with :guilabel:`Colorize` enabled, but much faster.

Color
   The color to tint the image with.
Blend Mode
   The blend mode to use to mix the color with the existing image.
   
   Normal
      This applied the color like a regular layer onto the input. This is useful for images where you want to have all opaque pixels the specified color, asif the layer were a single-color layer.
   Tint
      Interpolates between white and the current color. This is useful for images where you want to preserve any mid-tones.
   Custom
      Select any other blending mode you prefer.
Opacity
   How opaque or transparent the selected color should be.

.. _filter_color_transfer:

Color Transfer
--------------

This filter converts the colors of the image to colors from the reference image.
This is a quick way to change a color combination of an artwork to an already saved image or a reference image.

.. image:: /images/filters/Color-transfer.png

.. _filter_maximize_channel:

Maximize Channel
----------------

This filter checks for all the channels of a each single color and set all but the highest value to 0.

.. _filter_minimize_channel:

Minimize Channel
----------------

This is reverse to Maximize channel, it checks all the channels of a each single color and sets all but the lowest to 0.

.. _filter_propagate_colors:

Propagate Colors
----------------

This filter propagates, extends, the colors of [semi]opaque regions into the nearby fully transparent regions. This can be useful, for example, to automatically fill those areas in a way that there is a continuity in terms of color.

.. image:: /images/filters/propagate_colors_00.gif
   :align: center

Expansion Pattern
    This option allows to choose in which directions the pixels should propagate.

    .. figure:: /images/filters/propagate_colors_01.png
       :align: center

       From left to right: original image; rectangle shaped expansion (expand equally to orthogonal and diagonal directions); diamond shaped expansion (expand only to orthogonal directions); octagon shaped expansion (expand to orthogonal directions and a bit less to the diagonal directions).

Expansion Distance
    The pixels can be propagated only up to a given distance, or indefinitely, so that all the transparent areas are covered end-to-end.

    .. figure:: /images/filters/propagate_colors_02.png
       :align: center

       From left to right: original image; expanded image with unrestricted distance; expanded image with restricted distance.

Transparency Behavior
    This option allows control over whether the alpha channel should also be expanded or remain untouched.

    .. figure:: /images/filters/propagate_colors_03.png
       :align: center

       From left to right: the original image; the expanded image with expanded alpha channel; the expanded image preserving the alpha channel (note that it looks like the original one, although the color components were actually propagated into the transparent areas); image demonstrating the behavior of the previous example by applying a levels filter that makes the transparent areas semi-opaque to clearly see how the colors were truly propagated.

.. _filter_tone_gamut_map:

Tone/Gamut Map
--------------

.. versionadded:: 6.1

The Tone/Gamut map filter is meant to prepare HDR images for SDR output. It combines both a :guilabel:`Tone Map` filter and a :guilabel:`Gamut Map` filter. Because an HDR image is much brighter than an SDR image, a tone map filter is used to compress the tones into the SDR range. Often, a HDR image is also much more colorful than an SDR image, so much so that it causes hue distortions. The gamut map filter is used to push the HDR colors into the SDR range by reducing the colorfulness while keeping the hue constant.

.. figure:: /images/filters/tone_mapping_no_tone_map.png
   :align: center
   
   An HDR image converted to SDR without tone or gamut mapping, with colors that are out of range being clipped. Because the HDR colors are much brighter than SDR output can handle, values like RGB(0.5, 4.0, 8.0) get clipped to RGB(0.5, 1.0, 1.0), where to the proportions between the different channels change so much, that the hue shifts. This is the problem this filter tackles.

The gamut map filter can also be used to push wide gamut colors into the range of a smaller space. However, the most common use case of these, the conversion of sRGB to a smaller CMYK space rarely has hue distortions, and the built-in LUT of a CMYK profile is more than sufficient.

The gamut map filter uses :guilabel:`Relative Colorimetric` intent with :guilabel:`Blackpoint Compensation`. Once a Tone/Gamut map filter has been applied, the image needs to be converted to the target space with these same options. This filter cannot be used as a filter layer.

.. figure:: /images/filters/tone-gamutmap-piecewise-filmic.png
   :align: center
   
   The above image, now tone mapped with a :guilabel:`Piecewise Filmic` curve, and gamut mapped to sRGB. The tone mapping pushes the bright colors into range, while the gamut mapping moves the colorful colors into range by desaturating them while maintaining the hue. The result is slightly darker than the original, but the contrast is like how the image looks on an HDR screen, and there's no more hue shift towards cyan.

.. note::

    While gamut mapping will move colors into gamut, it only pushes them just onto the boundary of the gamut. This means that when used with soft proofing, and in particular out-of-gamut warnings, the warnings will not fade away despite using the filter.

Model
    The model in which the tone and gamut mapping takes place. The different models will give different results while gamut mapping. In particular the look of blue hues will differ between the following models.
    
    LAB
        Uses the LAB colorspace to do both tone and gamut mapping in. LAB is known for its blues skewing slightly purple, and this will reflect in the gamut mapping.
    XYZ (ICtCp)
        Uses xyY to do the tone mapping, and ICtCp with 203 nits reference white to do the gamut mapping.
    XYZ (OkLAB)
        Uses xyY to do the tone mapping and OkLAB to do the gamut mapping.
Tone Map
    This maps HDR images to SDR range. While it can work with PQ-encoded integer images, it is recommended to convert to linear floating point.
    
    Reinhard
        Applies the extended Reinhard tone mapping curve. :guilabel:`Max white` represents the maximum white of the image that will get mapped to 1.0.
    Piecewise Filmic
        Applies a more configurable filmic curve, based on Hable's piecewise filmic curve. A filmic curve is a curve that mimics the qualities of film stock, which, when mapped against linear light, has a flattened S-shape. The top of such a curve is called the "Shoulder" and the bottom the "Toe".
        
        Toe Strength
            The sharpness of the toe fall-off. 0.0 makes it linear, while 1.0 produces a sharp angle.
        Toe Length
            How much of the dynamic range is in the toe. 0.0 means none, while 1.0 is half the curve.
        Shoulder Strength
            Curvature of the shoulder. 1.0 is linear.
        Shoulder Length
            Determines the maximum white in stops, meaning that it scales to the power of 2.
        Shoulder Angle.
            Angle of the shoulder, determines the smoothness of the shift to full white.
Gamut Map
    This maps wide gamut colors into the target color space by reducing the chroma, while keeping the hue constant.
    
    Target Gamut
        The color profile to which to tone map.
    Method
        The gamut mapping method to use. For grayscale profiles, this isn't used at all, instead the chroma is reduced completely.
        
        Minimum Delta E
            Uses a binary search algorithm to find the closest color (determined by the delta E algorithm) in gamut, while reducing the chroma.
        Use Chroma-Lightness Cusp map
            This builds a map of the most chromatic colors and their lightness at a given hue. Slighty less precise than Minimum Delta E, but also faster. This method only works with CMYK and RGB target models, and will fall back on Minimum Delta E for unsupported models.
