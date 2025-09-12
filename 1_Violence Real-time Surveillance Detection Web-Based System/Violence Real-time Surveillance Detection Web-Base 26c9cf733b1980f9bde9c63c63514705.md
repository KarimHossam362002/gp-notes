# Violence Real-time Surveillance Detection Web-Based System

# Problem Definition

### **Problem**

Violent incidents in public and private spaces often go unnoticed until after they have escalated, causing harm to individuals and property. Traditional surveillance systems passively record video footage without the ability to identify or respond to violence in real time. This delay in detection results in slow response times by security personnel or authorities, increasing the risk of severe consequences.

### **Proposed Solution**

The **Violence Real-time Surveillance Detection System** addresses this issue by continuously monitoring video feeds and automatically detecting violent behaviors as they occur. Once violent activity is detected, the system immediately raises alerts to security staff or law enforcement, enabling faster intervention and reducing potential harm.

![Untitled.png](Untitled.png)

![image.png](image.png)

# Technologies Used

1. Ai
⇒  Object Detection: Yolo Library
    
    ⇒  Computer vision: OpenCV (drawing bounding boxes on detected objects)
    
    **⇒ PyTorch (or TensorFlow) for recognizing patterns** 
    
    - For deep learning models(CNN+LSTM models.)
    
    ⇒  **NumPy** / **Pandas**
    
    - For numerical operations and handling structured datasets of labeled videos.
    - Matplotlib
2. Web
⇒ MEAN Stack ( **M**ongoDB, **E**xpress, Angular, NodeJS)
    - **M**ongoDB: A NoSQL, object-oriented database designed for use with cloud applications
    - **E**xpress: A web application framework for Node(.js) that supports interactions between the front end (e.g., the client side) and the database
    - **A**ngular:  Often referred to as the “front end"; a client-side JavaScript framework used to create dynamic web applications to work with interactive user interfaces
    - **N**odeJS: The premier JavaScript web server used to build scalable network applications

[https://www.youtube.com/watch?v=usqwC2MIho8&t=26s](https://www.youtube.com/watch?v=usqwC2MIho8&t=26s)

# Plan

step 1. Import libraries 

![image.png](image%201.png)

step 2. Prepare Data 

frames (violence vs non-violence)

step 3. Build the Neural Network Model
[https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html](https://docs.pytorch.org/tutorials/beginner/basics/buildmodel_tutorial.html)

step 4. **Define Loss Function & Optimizer**

- **Loss function** tells the model *how wrong it is*
- **Optimizer** adjusts the model’s internal weights to reduce that error over time

step 5. Train The Model

![image.png](image%202.png)

# References

1. Data Sets:
[https://www.kaggle.com/datasets/mohamedmustafa/real-life-violence-situations-dataset/](https://www.kaggle.com/datasets/mohamedmustafa/real-life-violence-situations-dataset/)
    
    [https://www.kaggle.com/datasets/iraqai/violencewights-combo94-cnn-lstm/data](https://www.kaggle.com/datasets/iraqai/violencewights-combo94-cnn-lstm/data)
    
2. Articles
    
    LSTM : [https://www.youtube.com/watch?v=b61DPVFX03I&t=30s&ab_channel=IBMTechnology](https://www.youtube.com/watch?v=b61DPVFX03I&t=30s&ab_channel=IBMTechnology) 
    
3. GitHub Repos
    
    [https://github.com/Abdulrahman-Adel/Real-Life-Violence-Detection](https://github.com/Abdulrahman-Adel/Real-Life-Violence-Detection)
    
    [https://github.com/Rahul-Vasan/Realtime-Violence-Detection](https://github.com/Rahul-Vasan/Realtime-Violence-Detection)
    
4. Youtube Videos
    
    https://youtu.be/LbvSEq0ZGEk?t=111
    
    https://youtu.be/wAoi7i4usUo