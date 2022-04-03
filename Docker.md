## Docker image
  
### Front-end
* https://hub.docker.com/r/ชื่อ user/team-หมายเลขทีม-frontend:1.0
  
### Back-end
* https://hub.docker.com/r/banknachanon/team-2-backend/tags
## Best Practices for Writing Dockerfiles
> มีการใช้ Best Practices ด้วยกันสองข้อ
* Exclude with .dockerignore คือ การใช้ .dockerignore ในการยกเว้นเนื้อหาที่ไม่จำเป็นต้องนำไปใช้ อาทิเช่น node_modules
* Mininal Layer คือ การสร้าง Layer ของ Dockerfile ให้น้อยที่สุดโดยมีการแบ่งออกเป็น สาม Layer ได้แก่ FROM, COPY และ CMD