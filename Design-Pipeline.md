# Frontend

> Pipeline Frontend

![Frontend-pipeline](https://github.com/trabnm1313/SDTP/blob/dev/conception%20image/Assets/Week6/pipeline-Frontend.png?raw=true)

### Pull Code
* Stage 1 ทำการดึง Code มาจาก Branch `main` ของโปรเจค
### Download Dependencies
* Stage 2 ทำการดาวน์โหลดและติดตั้น Dependencies ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `yarn install`
### Component Test
* Stage 3 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `yarn components-testing`
### Deploy
* ทำการ Deploy (*ยังไม่มีการ Deploy)
### Connect Backend
* Stage 5 มีการเชื่อมต่อกับฝั่ง Backend
### End-to-End Test
* Stage 6 ทำการทดสอบในรูปแบบของ End-to-End Test โดยใช้คำสั่ง `yarn e2e_test`
### Noti
* Stage 7 ทำการสรุปผลของการทำงานทั้งหมดและแจ้งเตือนให้กับคนในทีม

***

# Backend

> Pipeline Backend

![Backend-pipeline](https://github.com/trabnm1313/SDTP/blob/dev/conception%20image/Assets/Week6/pipeline.png?raw=true)

> Description

* เพิ่มรายละเอียด