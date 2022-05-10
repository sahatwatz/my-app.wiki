# User Flow
ผู้ใช้งาน ใช้งานในรูปแบบของ <ins>Anonymous User</ins> โดยมี Flow ดังนี้
1. Explore Page : เมื่อเข้าสู่หน้านี้จะแสดงระบบค้นหา
2. Explore Page : ผู้ใช้ทำการกรอกข้อมูลเพื่อทำการค้นหา และกดค้นหา
3. Explore Page (Success) : ระบบจะแสดงข้อมูลเมื่อพบข้อมูล
3. Explore Page (Fail) : ระบบจะไม่แสดงข้อมูลเมื่อไม่พบข้อมูล

![firstuserflow](https://user-images.githubusercontent.com/50763717/167589797-b416b78c-1d7a-41d7-8980-1bf010a88a24.png)

# UI Flow

## หน้าแรกของเว็บไซต์ (Explore Page)

![explore_page](https://user-images.githubusercontent.com/50763717/167592593-b603e7ff-7d09-4992-a0ee-bce1822a0c2d.png)

***
## ระบบค้นหา (Search Engine)

![search_engine](https://user-images.githubusercontent.com/50763717/167593103-e975db6d-6421-47d3-ad17-cfdfd4871251.png)

***
## ระบบแสดงข้อมูลที่ค้นหา

![result](https://user-images.githubusercontent.com/50763717/167593314-a7e880bd-0b68-4ce8-9336-77f01abfa48e.png)



# Acceptance Test
**Feature: ระบบค้นหา**\
\
Feature นี้จะทำการรับค่าและแสดงข้อมูล
- ผู้ใช้ควรจะเห็นระบบค้นหาข้อมูล และข้อมูลที่พบ

| No. | Case | Description | Expect output |
|---|---|---|---|
| 1 | ตัวอักษรที่เป็น Text มีความถูกต้อง | มีการสะกด ความหมาย และการใช้งานที่ถูกต้องต่อบริบทของการใช้งาน | ค้นหาหลักสูตรปริญญาตรี |
| 2 | ผลการค้นหาต้องแสดงจำนวนผลการค้นหาที่พบให้ถูกต้อง | เพื่อทดสอบว่ามีการใช้ฟังก์ชั่นค้นหาจริง โดยจะแสดงเป็นจำนวนรายการค้นหาที่พบ | ผลการค้นหา : 35 รายการ |
| 3 | ระบบค้นหารับค่าได้ถูกต้อง | มีการรับค่าเพื่อไปใช้ในการค้นหารายการข้อมูล | รับค่าได้อย่างถูกต้อง |


# Technical

## Front-End

### Components
| No. | Component | Description |
|---|---|---|
| 1 | Explore | parent component ใหญ่ที่สุดของหน้า Explore Page |
| 2 | SearchEng | ตัว component ที่ใช้ในการกรอกค่า |
| 3 | Result | แสดงรายละเอียดในลักษณะ Card |
| 4 | ResultCard | แสดงรายละเอียดของข้อมูลที่ได้ทำการค้นหา |



