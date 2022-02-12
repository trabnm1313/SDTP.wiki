# Firebase
ในส่วนของการ Deploy นั้นแบ่งออกเป็น 2 ส่วน ได้แก่

## Firebase Hosting

<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Deployment/Firebase%20Hosting.png?raw=true" width="600">

ส่วน Frontend โดยจะใช้ Hosting Service ของ Firebase ในส่วนนี้สามารถใช้งานได้ โดยมีเงื่อนไขว่าต้องไม่เกิน 360MB/Day จะสามารถใช้งานได้ฟรี

## Cloud Function

<img src="https://github.com/trabnm1313/SDTP/blob/main/conception%20image/Assets/Deployment/Cloud%20Function.png?raw=true" width="600">

ในส่วน Backend จะใช้เป็น Cloud Function ของ Firebase เช่นกัน แต่ในส่วนนี้หากมีการใช้งานเกินเงื่อนไขนั้น จำเป็นจะต้องเสียเงิน ซึ่งในตอนนี้ยังไม่มีการจ่ายเงินแต่อย่างใด เพียงแต่จำเป็นต้องผูกบัญชีธนาคารเพื่อให้สามารถ Deploy ขึ้น Server ได้