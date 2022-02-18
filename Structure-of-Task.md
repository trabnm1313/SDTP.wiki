# Structure of Task

![Main page task](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Task/Task-Frontend-MainPage.png?raw=true)

_ตัวอย่าง Task หน้า Main_

## Task Period

**ในส่วนการกำหนดระยะเวลาของ Task**
* โดยที่ระยะเวลาแต่ละ Task นั้นจะขึ้นอยู่กับ Sub Tasks
* Subtasks คืองานจริงๆที่จะเกิดขึ้น โดยจะบรรจุอยู่ภายใน Tasks ต่างๆ เพื่อเป็นการบ่งบอกว่า Task กับ Subtasks เหล่านั้นเกี่ยวข้องกัน 
* ในแต่ละ Tasks นั้นจะถูกแบ่งออกเป็น Sub Tasks ละ 1 ชั่วโมง (เวลาอาจปรับเปลี่ยนตามความยากง่ายของงานนั้น ๆ) 
* เวลาที่กำหนดในแต่ Sub Tasks นั้นมาจากการแบ่งเวลาทำงานใน 1 วันของทีม ก็คือ 2 ชั่วโมง/วัน 
* ทำให้ในแต่ละวันสามารถทำงานได้ 2 Subtasks/วัน 
* ผู้รับผิดชอบสามารถเพิ่ม/ลด ระยะเวลาตามความเหมาะสมได้ 

## Task Assigning

## Frontend
| <img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Profile%20Team/Cheesekung.jpg?raw=true" width="120"> | <img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Profile%20Team/EveGalaxy.jpg?raw=true" width="120">  | <img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Profile%20Team/Sumate208.png?raw=true" width="120"> |
| :---: | :---: | :---: |
| ปิยะพิชฌ์ จุลพันธ์ | วรเมธ สาริกาเกตุ | สุเมธ ศิลมั่น |

## Backend
| <img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Profile%20Team/ReViewIVizz.jpg?raw=true" width="120"> | <img src="https://github.com/Bot-Bank100/SDTP/blob/picture/profile/%E0%B8%A3%E0%B8%B9%E0%B8%9B%E0%B9%82%E0%B8%9B%E0%B8%A3.jpg?raw=true" width="120">  | <img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Profile%20Team/trabnm1313.jpg?raw=true" width="120"> |
| :---: | :---: | :---: |
| เกษราภรณ์ เดชบุญ | ณชนน บุญสนอง | ธนาทร เรืองอารี |

**ในส่วนการกำหนดผู้รับชอบงาน**
 * Tasks แต่ละตัวจะมีการติด Tags ไว้เสมอเพื่อบ่งบอกว่าจะเป็นงานที่ส่วนไหนต้องรับผิดชอบ จะแบ่งโดยการแยก Tags: Frontend/Backend ไว้อย่างชัดเจน 
 * ทำให้ผู้ที่ต้องการทำ Task นั้น ๆ เลือกลงชื่อรับผิดชอบงานตามหน้าที่ที่กำหนด 
 * ในแต่ละ Task ไม่จำเป็นต้องมีผู้รับผิดชอบ แต่ใน Subtasks ทุกตัวต้องมีผู้ที่รับผิดชอบเสมอ และจะมีผู้รับผิดชอบเพียงคนเดียวเท่านั้น 

## Task Acceptance Test
**ในส่วนของเงื่อนไขในการสำเร็จของแต่ละ Task** 
 * เมื่อทำ Sub Tasks ครบหมดแล้ว และกด Mark Complete 
 * เมื่อหมดครบกำหนดเวลาจบ Sprint 
 * เมื่อทำครบตามเงื่อนไขของ Task นั้น ๆ เช่น สามารถแสดงผลหน้า Main ได้ตามที่ Design ไว้

## Reference with Commit Message
ยกตัวอย่างการ Merge ของ **Task: หน้า Main** ของ **Feature-Random Menu**
> ในที่นี้ มี Commit message โดยความหมายคือ 🎉: Merge Feature-Random Menu ไปที่ Branch dev

![Merge Commit RandomMenu](https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Task/Merge%20feature%20RandomMenu.png?raw=true)

_ตัวอย่าง Merge หน้า Main_

***