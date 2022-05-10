# User Flow
ผู้ใช้งาน ใช้งานในรูปแบบของ <ins>Anonymous User</ins> โดยมี Flow ดังนี้
1. Explore Page : เมื่อเข้าสู่หน้านี้จะแสดงเมนูอยู่ทางซ้ายบน
2. Explore Page : ผู้ใช้ทำการคลิกที่เมนู แล้วจะพบรายการเมนู
3. Explore Page : ผู้ใช้เลือกเมนูที่ต้องการ
3. Destination Page: ระบบจะเปลี่ยนหน้าเว็บไซต์ไปตามเมนูที่เลือก

![seconduserflow](https://user-images.githubusercontent.com/50763717/167596527-43a3a4da-6dd6-4944-966b-eea29dc9c621.png)


# UI Flow

## เมนู(กรอบสีแดง) (Explore Page)

![menu](https://user-images.githubusercontent.com/50763717/167597229-827f942d-db46-44f7-87d0-b6bf4ed30cad.png)


***
## รายการเมนู (Menu List)

![menu_list](https://user-images.githubusercontent.com/50763717/167597609-b0183886-08a7-43f4-9086-d57b21df5735.png)

# Acceptance Test
**Feature: ระบบเมนู**\
\
Feature แสดงรายการเมนู และสามารถคลิกเพื่อไปยังหน้าต่อไปได้
- ผู้ใช้ควรจะเห็นรายการเมนู และสามารถคลิกที่รายการเมนูได้

| No. | Case | Description | Expect output |
|---|---|---|---|
| 1 | ตัวอักษรที่เป็น Text มีความถูกต้อง | มีการสะกด ความหมาย และการใช้งานที่ถูกต้องต่อบริบทของการใช้งาน | คู่มือใช้งานระบบสมัคร |
| 2 | แสดงรายการเมนูให้ครบถ้วน | เพื่อให้ทราบว่ามีเมนูครบถ้วน | ผลการค้นหา : 6 รายการเมนู |
| 3 | ไอคอนมีความถูกต้องตามประเภทเมนู | มีการใช้รูปภาพประกอบให้ตรงตามแต่ละเมนู | ICON |


# Technical

## Front-End

### Components
| No. | Component | Description |
|---|---|---|
| 1 | Explore | parent component ใหญ่ที่สุดของหน้า Explore Page |
| 2 | Menu | แสดงรายละเอียดเมนูในรูปแบบ Card |
| 3 | MenuCard | แสดงชื่อเมนู Icon และสามารถคลิกได้ |




