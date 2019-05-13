## Initialization
-  A series of variables are initialized... two most important being a _pool_ of workers that will use a group of multiprocessing queues to process frames, and the actual _webcam stream_ that will take frames as input. 
* A _socket_ is created at a given port which is used as an output for the gesture commands. When a client connects to this port, the webcam begins reading in frames and adding them to `input_q` which is used by the workers. 
---
## Workers
The **workers** initialized in the pool do three core tasks.
1. Load the graph model.
2. Process the frames read from input against this graph model.
3. Draw a bounding box on the image using the detection information and add to output.

## 1. Load the Graph Model
* A frozen graph exists in the directory (_hand_inference_graph/frozen_inference_graph.pb_) that has been trained on hands for object detection.
* The graph is loaded by the function `load_inference_graph` pointing to the frozen graph.
* A session is created that can perform the relevant calculations relating to the detection.

## 2. Process Frames
* A frame is taken from a webcam stream, flipped, and put into a queue.
* A pool is made that creates Asynchronous workers to run image processing tasks on frames.
* The task being performed is object detection, and bounding boxes and scores are found for each frame based on the passed detection_graph. 

## 3. Drawing to Output
* The boxes and scores are used within the `draw_box_on_image` function to add cv labels onto a frame in accordance with the detected position. 
* A threshold is set for what is determined as a match, and only the boxes with a score above that threshold are drawn to the frame. 
* An additional measurement, the midpoint of the box _(mid_x, mid_y)_, is calculated and added to a `midpoint_list`. 
* The workers then add this `midpoint list` to the `midpoint queue` which is used to determine gestures. 

---

## Determining Gestures
* The script runs a loop that reads in drawn frames from the output, and checks values within the midpoint queue.
* If there exists values within the midpoint queue, then a delta value is created that checks against previous x, y values of the midpoint. 
* If the delta is sufficiently small (small deltas are preferred across timesteps*), then a message is sent with the delta information. 
* The JMOL app interprets this command (currently all that is implemented is `rotate`) which is a JSON message in this form: 
* The current midpoint values become previous midpoint values which are then compared against new frames. 

