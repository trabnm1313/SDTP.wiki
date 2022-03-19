# Frontend

> Pipeline Frontend

![Frontend-pipeline](https://github.com/trabnm1313/SDTP/blob/dev/conception%20image/Assets/Week6/Frontend-pipeline.png?raw=true)

### Pull Code
* Stage 1 ทำการดึง Code มาจาก Branch `main` ของโปรเจค

```
pipeline {
    agent any

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'dev', url: 'https://github.com/trabnm1313/SDTP.git'
            }
        }
```

### Download Dependencies
* Stage 2 ทำการดาวน์โหลดและติดตั้น Dependencies ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `yarn install`

```
stage('Download Dependencies') {
            steps {
                dir("app"){
                    sh 'yarn install'
                }
            }
        }
```

### Component Test
* Stage 3 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `yarn components-testing`

```
stage('Conponents Testing') {
            steps {
                dir("app"){
                    sh 'yarn run components-testing'
                }
            }
        }
```

### Deploy
* ทำการ Deploy (*ยังไม่มีการ Deploy)
### Connect Backend
* Stage 5 มีการเชื่อมต่อกับฝั่ง Backend
### End-to-End Test
* Stage 6 ทำการทดสอบในรูปแบบของ End-to-End Test โดยใช้คำสั่ง `yarn e2e_test`
```
stage('E2E Testing') {
            steps {
                dir("app"){
                    echo "E2E mockup"
                }
            }
        }
    }
```
### Noti
* Stage 7 ทำการสรุปผลของการทำงานทั้งหมดและแจ้งเตือนให้กับคนในทีม

***

# Backend

> Pipeline Backend

![Backend-pipeline](https://github.com/trabnm1313/SDTP/blob/dev/conception%20image/Assets/Week6/pipeline.png?raw=true)

## Pull Code
* Stage 1 ทำการดึง Code มาจาก Branch `backend-jest-testing` ของโปรเจค
## Download Dependencies
* Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependencies ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง `npm install`
## Unit Test
* Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง `npm unit_test`
## Component Test
* Stage 4 ทำการทดสอบในรูปแบบของ Component Test โดยใช้คำสั่ง `npm component_test`
## Deploy
* Stage 5 ทำการ Deploy ลง Firebase
### Database
* มีการเชื่อมและใช้ข้อมูลใน Database 
## End-to-End Test
* Stage 6 ทำการทดสอบในรูปแบบของ End-to-End Test โดยใช้คำสั่ง `npm e2e_test`
### Database
* มีการเชื่อมและใช้ข้อมูลใน Database 
## Noti
* Stage 7 ทำการสรุปและบันทึกผลของการทำงานทั้งหมดให้กับคนในทีมผ่าน log