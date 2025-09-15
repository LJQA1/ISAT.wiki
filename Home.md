Welcome to the ISAT wiki!
# First, take a look at the main interface of the tool
Here, different annotation tasks can be selected and different model weights can be loaded simultaneously, so that automated annotation can be performed using the previously loaded model weights in the subsequent annotation process.
![alt](https://github.com/LJQA1/ISAT/blob/main/back.png)

# Take another look at the work page
The image displayed here during the semantic segmentation annotation task can be labeled with custom tags for image annotation.
![alt](https://github.com/LJQA1/ISAT/blob/main/work.png)

# Then, let's take a look at the software architecture
ISAT is built on the PyQt5 framework, adopting a front-end/back-end separation architecture and using the signal-slot mechanism to enable efficient communication between UI interactions and logic processing.
![alt](https://github.com/LJQA1/ISAT/blob/main/architecture.jpg)

# Finally, let's take a look at the workflow of the software
ISAT's workflow: Users import images, select a task type (e.g., segmentation, detection), and choose automatic annotation (using a pre-trained model) or manual annotation; results can be refined interactively and saved as JSON files.
![alt](https://github.com/LJQA1/ISAT/blob/main/architecture.jpg)



