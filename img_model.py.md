### Image Processing - `img_model.py`

The `img_model.py` module is a crucial part of the Automatic License Plate Recognition (ALPR) system, providing a comprehensive suite of image processing functions. These functions are instrumental in enhancing image quality, performing geometric transformations, and preparing images for further analysis, such as license plate detection and character recognition.

## Overview

This module leverages OpenCV and PIL (Python Imaging Library) to implement various image manipulation techniques, including sharpening, brightening, rotating, and skew correction. The functions are designed to process images in a way that improves the accuracy of the subsequent license plate recognition steps.

## Key Functions

### Image Enhancement
- **`sharpen_new(img)`**: Applies color quantization using K-means clustering to sharpen images.
- **`sharpen_image(img)`**: Sharpens an image using a predefined kernel.
- **`brighten_image(img)`**: Increases the brightness of an image using PIL's ImageEnhance.

### Geometric Transformations
- **`rotate_image(image, angle)`**: Rotates an image by a specified angle.
- **`compute_skew(src_img)`**: Calculates the skew angle of an image for correction.
- **`deskew(src_img)`**: Corrects the skew of an image based on the computed angle.

### Image Preprocessing
- **`grayscale(image)`**: Converts an image to grayscale and applies noise removal and font thickening.
- **`noise_removal(image)`**: Removes noise from an image using morphological operations.
- **`thin_font(image)`** / **`thick_font(image)`**: Modifies the font thickness in an image.

### Utility Functions
- **`opencv_resize(image, ratio)`**: Resizes an image by a given ratio using OpenCV.
- **`approximate_contour(contour)`**: Simplifies contours to a more basic shape for analysis.
- **`get_receipt_contour(contours)`**: Identifies the contour of a receipt from a list of contours.
- **`wrap_perspective(img, rect)`**: Applies perspective wrapping to an image.

### Image Conversion
- **`to_img_opencv(imgPIL)`** / **`to_img_pil(imgOpenCV)`**: Converts between PIL images and OpenCV images.
- **`convert_cv_image_to_qt_image(cv_img)`**: Converts an OpenCV image to a Qt image for display in the GUI.

### Advanced Image Processing
- **`controller(img, brightness=250, contrast=150)`**: Adjusts the brightness and contrast of an image.
- **`draw_fps(videoFrame, fps)`**: Draws frames per second (FPS) information on a video frame for performance monitoring.
- **`resize_image(image_matrix, nh, nw)`** and **`concat_images(image_set, how)`**: Provide additional utilities for resizing and concatenating images.

## Conclusion

The `img_model.py` module is integral to the preprocessing and enhancement of images within the ALPR system. By improving image quality and correcting geometric distortions, this module significantly contributes to the system's overall performance and accuracy in license plate recognition. The comprehensive set of functions it offers allows for a versatile approach to image processing, catering to the varied requirements of different stages in the ALPR pipeline.