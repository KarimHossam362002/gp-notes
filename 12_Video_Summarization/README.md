# Untitled

# Video Summarization Tool

## Abstract

The system aims to help people learning from video content by providing a summary (with options for the length of the summary) for a video given to the system whether its online or locally and the system should provide the key frames (images) from the video in their context inside the summary to help people visualize the info without continuously checking the video.

(Advanced Feature)[optional] The system also will provide the ability to give a summary about multiple videos provided to him related to the same topic.

for example: u have 3 videos explaining the sorting algorithms and u want to summarize them and combine them , u can provide the 3 links to the system and it will generate the summary as mentioned previously.

This project will help many people to gain value from valuable videos that they don’t have time to watch and provide different ways to learn the same content.

## How / Steps

1- Download the video (if it is online not local)

2- will understand

- audio → transcribe the audio first using models like vosk or whisper then use (pre-trained models APIsas training a model on various scientific topics will be impossible for a graduation project)
- video →should detect the key frames then analyze them then combine the content out of these frames and combine them with the audio transcribtion then giving it to the NLP Models.

## Models

- transcribe (vosk or whisper)
- NLP (pretrained models)
- Visual (CNN / yolo / opencv / vgg16)

## Previous Work (scholars)

- [https://ieeexplore.ieee.org/abstract/document/9594911](https://ieeexplore.ieee.org/abstract/document/9594911)
- https://link.springer.com/chapter/10.1007/978-3-642-33564-8_1
- [https://link.springer.com/chapter/10.1007/978-3-642-33564-8_1](https://link.springer.com/chapter/10.1007/978-3-642-33564-8_1)