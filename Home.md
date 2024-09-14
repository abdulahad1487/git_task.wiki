Welcome to the git_task wiki!
## 2. Face Detection:
The `detect_faces` function processes each frame to detect faces using the YOLOv3 model. It returns the coordinates of detected faces along with the confidence scores for each detection. A face is considered detected if the confidence score exceeds the 50% threshold.

### `detect_faces(img, net, output_layers, confidence_threshold=0.5)`
- **Purpose**: Detects faces in an image using the YOLO model.
- **Parameters**:
  - `img`: Image in which faces are to be detected.
  - `net`: Loaded YOLO network.
  - `output_layers`: Layers from the YOLO model.
  - `confidence_threshold`: Minimum confidence to consider a detection valid.
- **Returns**: 
  - Processed image with bounding boxes.
  - List of detected face coordinates.
  - Their confidence scores.
