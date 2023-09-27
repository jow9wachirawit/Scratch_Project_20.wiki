
![flip 3D](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/63f5a7be-bd5c-407d-82b9-05c8cfa16cf8)

# Concept
1. เกมนี้เป็นเกมแนว puzzle และ simulation 
2. เป้าหมายหลักของเกมนี้คือ เดินบล็อคลูกบาศก์สีส้มให้ไปถึงช่องสี่เหลี่ยมสีม่วงเพื่อให้ผ่านด่านจนไปถึงด่านสุดท้าย

# Pose detection
**เหตุผลที่เลือกใช้ Pose detection**

มีความเเม่นในการตรวจจับท่าทางมากกว่า Image classification ในกรณีที่เปลี่ยนบุคคลที่ทำการตรวจจับการเคลื่อนไหว
**จากการหาข้อมูล** หากใช้ **Image classification** ควรมีใช่งานร่วมกับ **object detection** ด้วยเพื่อความเเม่นยำจึงคิดว่า Pose detection มีความเหมาะสมกว่าในการนำมาใช้ควบคุมเกม 

**เหตุผลที่ใช้การหันหน้าในการควบคุม**

Pose detection ของ teachable machinea ไม่สามารถตรวจจับนิ้วมืออย่างละเอียดได้จึงไม่เลือกใช้การใช้มือในการควบคุม เเละหากผู้เล่นมีความบกพร่องทางมือ ก็สามารถมีส่วนร่วมกับเกมได้



# วิธีการเล่น
1. ทิศทางการเคลื่อนที่ของบล็อคสีส้มจะถูกควบคุมผ่านการหันหน้า 
2. คำสั่งในการเคลื่อนที่ทั้งหมดได้แก่ Right Left Down Up และ Stop

![หน้าควบคุม1](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/5a679240-a864-4a45-b95c-72fc08ed7087)

3. เคลื่อนบล็อคสีส้มให้ไปถึงบล็อคสีม่วงเพื่อเปลี่ยนด่าน
4. อุปสรรคของเกมคือห้ามแตะโดนบล็อคสีแดงและห้ามออกนอกช่องบล็อคสีฟ้า มิฉะนั้นบล็อคสีส้มจะถูกส่งกลับไปยังจุดเริ่มต้น
5. หากผ่านด่านทั้งหมดถือว่าชนะ
6. คลิปวีดีโอการสอนเล่น https://drive.google.com/file/d/17ZweZ7nCPoqMfZelvOwXkCmb9nGCvfP6/view?usp=drive_link

# Map
![1 1](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/2ad16a4f-55dd-4892-be50-2a644acd755d)

![1 2](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/0782f901-c649-4062-a021-0321e7881e49)

![1 3](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/1720a03a-4d55-4f94-bd2d-c1cce40416d4)

![1 4](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/91bffe67-7ac3-4d12-b538-0912882d1ce4)

![1 5](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/15f87bd1-bb74-4363-a8de-7b060edaadeb)


# Link game Machine Learning

https://drive.google.com/drive/folders/1Jqrg4BwiCW9QXMQPzXvvouBf_bbwo9im?usp=drive_link

# สมาชิก

![IMG_7606](https://github.com/KaiZer003/Scratch_Project_20/assets/141804351/36dc2ae8-058b-4ff2-b1a1-8556a524c026)

สมาชิก จากซ้าย-ไปขวา

1. นายวชิรวิทย์ ไชยมาตย์ 660612156 (เจ้านาย) หน้าที่ Programmer
2. นางสาวธนพร ตั้งผดุงสุข 660610762 (ไอติม) หน้าที่ Designer
3. นางสาวนพรดา กฤษวัฒนานนท์ 660610766 (ฝ้าย) หน้าที่ Project Manager/Designer
4. นายคณาธิป เชียงทอง 660612139 (ออกัส) หน้าที่ Tester/Programmer
