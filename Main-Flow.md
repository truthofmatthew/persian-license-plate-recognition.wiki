

## 📋 Detection Process Steps

1. **Stream Video Frames**: The process begins with streaming video frames from the video source to the Worker1 thread. This is the initial step where the application captures live or pre-recorded video to be processed for license plate detection.

2. **Detect License Plate**: Worker1 then sends each video frame to the ModelPlate, which is a YOLOv5 model trained to detect license plates. The model analyzes the video frame to identify the presence of any license plates.

3. **Return Plate Coordinates**: Once a license plate is detected, ModelPlate returns the coordinates of the detected license plate to Worker1. These coordinates define the location of the license plate within the video frame.

4. **Detect Characters on Plate**: Worker1 uses the coordinates to extract the license plate region from the frame and sends it to ModelChar, another YOLOv5 model, this time trained to detect characters on the license plate. ModelChar processes the cropped license plate image to recognize the individual characters on the plate.

5. **Return Character Data**: After detecting the characters, ModelChar returns the character data, including the recognized characters and their confidence levels, back to Worker1. This data encapsulates the textual content of the license plate.

6. **Update UI with Detection Results**: Worker1 forwards the detection results, including the license plate image, recognized characters, and their confidence levels, to the MainWindow. The MainWindow then updates the user interface to display the detection results, providing real-time feedback to the user.

7. **Store Detection Results**: The MainWindow sends the detection results to the Database for storage. This step involves recording the detected license plate characters, images, and other relevant data in the system's database for future reference or analysis.

8. **Confirm Storage**: The Database acknowledges the successful storage of detection results and confirms this back to the MainWindow. This confirmation ensures the integrity and reliability of the data storage process.

9. **Continue Video Stream**: Following the update of the UI and confirmation of data storage, the MainWindow instructs Worker1 to continue streaming video frames. This marks the completion of one detection cycle and the beginning of the next, allowing for continuous, real-time license plate detection and recognition.

![](https://raw.githubusercontent.com/mtkarimi/smart-resident-guard/main/repo_images/detection_steps.png)

## 🏁 Conclusion

The LPR application's detection process efficiently combines video processing, machine learning models, and user interface updates to achieve real-time license plate recognition. By following the outlined steps, the system ensures accurate detection and recognition of license plates, along with effective data storage and user feedback mechanisms. This document provides a comprehensive overview of the detection process within the LPR application, facilitating understanding and further development.

