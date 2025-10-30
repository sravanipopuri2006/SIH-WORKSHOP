# SIH-WORKSHOP
## Smart India Hackathon - AI-based Classroom Attendance from Face Recognition
# Overview
This project automates classroom attendance using face recognition technology. Students’ faces are detected and recognized from photos taken during class, marking their attendance and generating reports.

# Features
Detects faces in classroom images

Matches detected faces with known student images

Automatically marks attendance as Present/Absent

Simple CSV and visual output

## Requirements
Python 3.x

Libraries: face_recognition, opencv-python, numpy

## Setup
# bash
git clone https://github.com/sravaipopuri2006/ai-classroom-attendance.git
cd ai-classroom-attendance
Install required libraries:

# bash
pip install face_recognition opencv-python numpy
Place known student images (e.g., Alice.jpg, Bob.jpg, etc.) in the project folder.
# Usage
Run the attendance script:
# bash
python attendance.py
Sample output:
## Program
```
import cv2
import numpy as np
import face_recognition

# Dummy data: Known student images and names
known_face_encodings = []
known_face_names = ['Alice', 'Bob', 'Charlie', 'David']

for name in known_face_names:
    student_image = face_recognition.load_image_file(f"{name}.jpg")
    known_face_encodings.append(face_recognition.face_encodings(student_image)[0])

# Load classroom image
classroom_img = face_recognition.load_image_file("classroom.jpg")
face_locations = face_recognition.face_locations(classroom_img)
face_encodings = face_recognition.face_encodings(classroom_img, face_locations)

attendance = {}

for face_encoding in face_encodings:
    matches = face_recognition.compare_faces(known_face_encodings, face_encoding)
    name = "Unknown"
    if True in matches:
        first_match_index = matches.index(True)
        name = known_face_names[first_match_index]
    attendance[name] = "Present" if name != "Unknown" else "Absent"

print("Attendance Report:")
for name in known_face_names:
    status = attendance.get(name, "Absent")
    print(f"{name}: {status}")

```

## Output
```
Attendance Report:
Alice: Present
Bob: Absent
Charlie: Present
David: Absent
```
## Sample Output:
<img width="465" height="470" alt="image" src="https://github.com/user-attachments/assets/5cf935a5-3e36-4a8a-9de9-38ebeccd869e" />


