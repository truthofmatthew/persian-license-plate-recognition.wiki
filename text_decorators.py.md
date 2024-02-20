### Text Decorators - `text_decorators.py`

The `text_decorators.py` module is a utility script in the Automatic License Plate Recognition (ALPR) system designed to handle text manipulation and formatting tasks, particularly focusing on the conversion and cleaning of license plate texts. This module plays a crucial role in ensuring the accuracy and consistency of plate data throughout the application.

## Overview

The script includes functions for processing both English and Persian texts, converting numbers, and determining similarity between strings. It leverages libraries such as `arabic_reshaper` and `bidi.algorithm` for handling Arabic script reshaping and bidirectional text, ensuring correct display and processing of Persian characters.

## Key Functions

### `join_elements(s)`
Concatenates elements of a list into a single string, effectively handling `None` values to avoid inclusion in the final string output.

### `split_string_language_specific(s, english=False)`
Splits a string into a list of characters or words with special handling for Arabic and Persian texts, including digit and non-alphanumeric character handling.

### `reshape_persian_text(string)`
Utilizes the `arabic_reshaper` and `bidi.algorithm` libraries to reshape and reorder Persian script for correct display in environments that do not support Arabic text shaping.

### `convert_english_to_persian(license_plate, display=False)`
Converts English characters and digits in a license plate to their Persian equivalents, with an option to return the result as a display-ready string.

### `convert_persian_to_english(license_plate)`
Converts Persian characters in a license plate to English equivalents, facilitating processing and storage in systems requiring Latin script.

### `get_license_plate_regex(chosen_item='plateWhole')`
Retrieves regex patterns for validating and extracting different parts of a license plate, supporting validation of whole plates, numerical parts, or code sections.

### `clean_license_plate_text(plateArray)`
Cleans and extracts valid license plate text from an input array by applying regex patterns, ensuring standardized plate text format for processing.

### `convert_persian_numbers(text)`
Converts Persian numbers to their English equivalents within a string, addressing compatibility issues with systems that only support ASCII digits.

### `check_similarity_threshold(a, b)`
Evaluates the similarity between two strings, returning `True` if they are considered similar by a predefined threshold (e.g., 80% similarity).

### `find_longest_common_substring(s1, s2)`
Identifies the longest common substring between two strings, a utility function used in calculating similarity percentages.

### `calculate_similarity_percentage(s1, s2)`
Computes the similarity percentage between two strings based on the longest common substring, offering a measure of similarity for decision-making processes.

### Miscellaneous Functions
Includes functions for printing string similarity measures, converting strings to ASCII values, and handling lists and strings for specific use cases within the ALPR system.

## Conclusion

The `text_decorators.py` module is integral to the ALPR system's text processing capabilities, ensuring that license plate data is accurately recognized, formatted, and displayed. By addressing the nuances of Persian and English text manipulation, this utility script enhances the system's versatility and effectiveness in handling diverse license plate formats.