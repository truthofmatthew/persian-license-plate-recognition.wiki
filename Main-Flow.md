### ALPR System Simple Pattern Flow

1. **Run Application**
   - The user launches the application, initializing the main window and GUI components.

2. **Start Video Processing**
   - The system begins capturing frames from a video source, which can be a live camera feed or a video file. This process runs in a background thread to keep the UI responsive.

3. **Detect License Plates**
   - For each frame, a YOLOv5 deep learning model processes the image to detect license plates within the frame.

4. **Crop Detected Plates**
   - Detected plates are cropped from the original frame for focused processing.

5. **Recognize Characters on Plate**
   - Another YOLOv5 model analyzes the cropped plate images to recognize the characters on the license plates.

6. **Format and Clean Plate Text**
   - The recognized characters are formatted and cleaned to ensure a standardized plate number format. This step includes converting characters and digits to a uniform language or format, if necessary.

7. **Database Check and Update**
   - The system checks the formatted plate number against a database to retrieve or update information about the vehicle or resident associated with the plate. This includes logging entry times and checking the resident's status.

8. **Update GUI with Recognition Results**
   - The GUI is updated in real-time to display the recognized plate, along with any associated data from the database (e.g., resident status, entry logs).

9. **Repeat Process**
   - The system continues to process video frames, detect and recognize license plates, and update the GUI with the results, looping back to step 2 until the application is closed or the video feed ends.