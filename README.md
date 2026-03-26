
---
# 📋 คำถามทดสอบความเข้าใจ (Assessment Questions)
---

# Todo

## ส่วนที่ 1: การทำความเข้าใจโค้ด

### คำถาม 1.1

เหตุใดจึงต้องแยก `duration` และ `timeLeft` ออกจากกัน อธิบายความแตกต่าง

**คำตอบ:**  
`duration` คือเวลาตั้งต้นของงาน (ค่าคงที่) ส่วน `timeLeft` คือเวลาที่เหลือซึ่งลดลงระหว่างการนับถอยหลัง  
การแยกตัวแปรทำให้สามารถรีเซ็ตเวลา คำนวณความคืบหน้า และเก็บข้อมูลต้นฉบับไว้ได้ หากใช้ตัวเดียวจะไม่ทราบเวลาเริ่มต้นของงาน

---

### คำถาม 1.2

`formatTime()` ฟังก์ชันนี้ทำความสำคัญอะไร? ถ้าไม่มีฟังก์ชันนี้ app จะเป็นยังไง

**คำตอบ:**  
ใช้แปลงวินาทีให้เป็นรูปแบบนาที:วินาที (MM:SS) เพื่อให้อ่านง่าย  
ถ้าไม่มี ผู้ใช้จะเห็นเวลาเป็นตัวเลขวินาที เช่น 1783 ทำให้ใช้งานยากและ UX แย่

---

### คำถาม 1.3

อธิบายข้อแตกต่างระหว่าง `setInterval()` และ `setTimeout()`

**คำตอบ:**  
`setInterval()` ใช้เรียกโค้ดซ้ำตามช่วงเวลา  
`setTimeout()` ใช้เรียกโค้ดเพียงครั้งเดียวในอนาคต  
ในแอป setInterval ใช้นับเวลา ส่วน setTimeout ใช้ลบ notification

---

## ส่วนที่ 2: ฟังก์ชันการทำงาน

### คำถาม 2.1

เมื่อผู้ใช้คลิกปุ่ม “▶️ เริ่ม” ครั้งแรก เกิดอะไรขึ้นในลำดับใด

**คำตอบ:**

1. เรียกฟังก์ชัน toggleTimer(id)
2. ตรวจสอบว่า task ยังไม่ทำงาน
3. ตั้งค่า isRunning = true
4. สร้าง setInterval ทำงานทุก 1 วินาที
5. ลดค่า timeLeft
6. อัปเดต UI
7. เมื่อเวลาเหลือ 0 → หยุด timer + แจ้งเตือน + เสียง

---

### คำถาม 2.2

ทำไมต้อง clearInterval() ก่อนตั้ง `task.isRunning = false`

**คำตอบ:**  
เพราะ setInterval ยังทำงานอยู่เบื้องหลัง หากเปลี่ยนสถานะก่อน timer จะยังลดต่อ ทำให้ข้อมูลกับ UI ไม่ตรงกัน จึงต้องหยุด loop ก่อน

---

### คำถาม 2.3

ถ้า timer หมดเวลาแต่ไม่มี clearInterval() จะเกิดอะไรขึ้น

**คำตอบ:**  
เวลาอาจติดลบ แจ้งเตือนซ้ำ เสียงดังไม่หยุด และเกิดการใช้ CPU ต่อเนื่อง (memory leak)

---

## ส่วนที่ 3: DOM และ UI

### คำถาม 3.1

renderTasks() ควรแยกเป็นฟังก์ชันใด

**คำตอบ:**

- renderEmptyState()
- renderTaskItem(task)
- renderControls(task)
- renderTimer(task)

---

### คำถาม 3.2

อัปเดต UI อย่างไร และมีวิธีอื่นหรือไม่

**คำตอบ:**  
ปัจจุบัน re-render HTML ใหม่ทั้งหมดทุกครั้งที่เวลาเปลี่ยน  
วิธีอื่นคืออัปเดตเฉพาะ element, ใช้ Virtual DOM หรือ framework เช่น React

---

### คำถาม 3.3

keypress event สำคัญอย่างไร

**คำตอบ:**  
ใช้กด Enter เพื่อเพิ่ม task หากลบออกต้องคลิกปุ่มเท่านั้น ทำให้ใช้งานช้าลงและ UX แย่ลง

---

## ส่วนที่ 4: Web Audio API

### คำถาม 4.1

หน้าที่ของการตั้งค่าเสียง

**คำตอบ:**

- frequency 800 → กำหนดความถี่เสียงแจ้งเตือน
- sine → รูปคลื่นเสียงนุ่ม
- gain 0.3 → ระดับความดัง 30%

---

### คำถาม 4.2

ทำไมเสียง 0.5 วินาที

**คำตอบ:**  
เพื่อแจ้งเตือนสั้น ๆ ไม่รบกวนผู้ใช้ หาก 2 วินาทีจะน่ารำคาญและ UX แย่ โดยเฉพาะหลาย task

---

## ส่วนที่ 5: Array Methods

### คำถาม 5.1

filter() ใช้ทำอะไร และมีวิธีอื่นไหม

**คำตอบ:**  
ใช้สร้าง array ใหม่ที่ไม่มี task ที่ต้องการลบ  
สามารถใช้ findIndex + splice แทนได้

---

### คำถาม 5.2

map() ใช้ทำอะไร

**คำตอบ:**  
ใช้แปลงข้อมูล task เป็น HTML  
เหมาะกว่า forEach เพราะคืนค่า array ทำให้สร้าง HTML ได้ง่าย

---

## ส่วนที่ 6: ข้อบกพร่องและการแก้ไข

### คำถาม 6.1

เริ่ม 2 task พร้อมกัน

**คำตอบ:**  
timer ทำงานแยกกันได้ แต่ใช้ CPU เพิ่ม

---

### คำถาม 6.2

รีเฟรชแล้ว task หาย

**คำตอบ:**  
เพราะข้อมูลอยู่ใน RAM แก้โดยใช้ localStorage

---

### คำถาม 6.3

ทดสอบเร็วขึ้น

**คำตอบ:**  
ลดเวลาเป็น 10 วินาที หรือใช้ debug mode / interval 100ms

---

## ส่วนที่ 7: Enhancement

### คำถาม 7.1

รีเซ็ต timer

**คำตอบ:**

```js
// รีเซ็ตเวลา task กลับไปค่าเริ่มต้น (30 นาที)
function resetTimer(id) {
  // หา task จาก id
  const task = tasks.find((t) => t.id === id);
  if (!task) return; // ถ้าไม่เจอให้หยุด

  // หยุด timer ที่กำลังทำงานอยู่
  clearInterval(task.intervalId);

  // ตั้งเวลาใหม่เป็นค่าเริ่มต้น (duration)
  task.timeLeft = task.duration;

  // เปลี่ยนสถานะเป็นหยุด
  task.isRunning = false;

  // อัปเดตหน้าจอใหม่
  renderTasks();
}
```

### 7.2 วิธีใดในการเก็บ tasks ไว้ใน LocalStorage เพื่อไม่ให้หายเมื่อรีเฟรชหน้า

```js
// บันทึกข้อมูล tasks ลงใน LocalStorage ของ browser
// JSON.stringify แปลง array/object → string เพราะ LocalStorage เก็บได้แค่ string
localStorage.setItem("tasks", JSON.stringify(tasks));

// โหลดข้อมูล tasks จาก LocalStorage กลับมาใช้
// JSON.parse แปลง string > array/object กลับมาเป็นข้อมูลเดิม
// ถ้าไม่มีข้อมูล (ครั้งแรกที่เปิดเว็บ) ให้ใช้ array ว่างแทน
tasks = JSON.parse(localStorage.getItem("tasks")) || [];
```

### 7.2 ถ้าต้องการให้ผู้ใช้กำหนดเวลา timer เอง จะต้องแก้ไขฟังก์ชันไหนบ้าง

แก้:

- HTML input
- addTask()
- formatTime()

### 8.1 ทำไม renderTasks() จึงต้องเรียกหลายครั้ง มีวิธี DRY ที่ดีกว่าหรือไม่

เพราะ UI ไม่ reactive ต้องวาดใหม่ทุกครั้ง ทางเลือกคือ update element หรือใช้ framework

### 8.2 ถ้าเปลี่ยนจาก setInterval เป็น requestAnimationFrame จะส่งผลดีหรือไม่

ไม่เหมาะ เพราะผูกกับ frame rate ส่วน timer ต้องการ 1 วินาที setInterval เหมาะกว่า

### 8.3 ในโค้ดที่ใช้ setInterval() มี Memory Leak ที่อาจเกิดขึ้นได้หรือไม่

เกิดได้ถ้าไม่ `clearInterval`

---

# Pomodoro

# 🧪 Lab 09 — Pomodoro Timer

---

## ส่วนที่ 1: ความเข้าใจเทคนิค Pomodoro

### 1.1 เทคนิค Pomodoro คืออะไร เหตุใดจึงเลือกใช้เวลา 25 นาที

Pomodoro คือเทคนิคบริหารเวลา โดยแบ่งการทำงานเป็นช่วงสั้น ๆ เพื่อรักษาสมาธิ

รูปแบบ:

- ทำงาน 25 นาที (Work)
- พัก 5 นาที (Break)
- ครบ 4 รอบ พักยาว 15 นาที

เหตุผลที่ใช้ 25 นาที:

- สมองโฟกัสได้ดีในช่วงสั้น
- ลดความล้า (mental fatigue)
- เริ่มงานง่ายขึ้น
- มี reward เป็นช่วงพัก

---

### 1.2 หากต้องการปรับเวลา Work/Break ให้แตกต่างจาก default (25/5) จะต้องแก้ไขโค้ดส่วนไหน

แก้ในส่วน settings input และ state

```js
state.workDuration = parseInt(workTimeInput.value) * 60;
state.breakDuration = parseInt(breakTimeInput.value) * 60;
```

รวมถึงตอน reset และ switch phase

### 1.3 ทำไมหลังจาก 4 รอบ (pomodoros) จึงมี Long Break ขนาด 15 นาที ประโยชน์คืออะไร

หลัง 4 รอบต้องพักยาวเพื่อให้สมอง recovery  
ช่วยลดความล้าและเพิ่มประสิทธิภาพระยะยาว

## ส่วนที่ 2: การจัดโครงสร้าง State

### คำถาม 2.1

ปัจจุบัน app เก็บ state อะไรบ้าง

**คำตอบ:**

- isRunning
- isWorkPhase
- timeLeft
- totalTime
- currentSession
- completedSessions
- workDuration
- breakDuration
- intervalId

---

### คำถาม 2.2

ทำไมจึงต้องมี rounds state หากแค่เก็บ phase ก็พอ

**คำตอบ:**  
เพราะ phase บอกได้แค่ว่า Work หรือ Break แต่ rounds ใช้ตรวจว่าครบ 4 รอบเพื่อเข้าสู่ Long Break

---

### คำถาม 2.3

ถ้าต้องการให้ Pomodoro Count อัปเดต เมื่อจบแต่ละ Work phase จะแก้ไขฟังก์ชันยังไง

**คำตอบ:**

```js
if (state.isWorkPhase) {
  state.completedSessions++;
}
```

## ส่วนที่ 3: Timer Logic

### คำถาม 3.1

อธิบายการทำงานของ setInterval() ในส่วน timer - จะเกิดอะไรขึ้นทุก 1 วินาที

**คำตอบ:**
ทุก 1 วินาทีจะลดค่า timeLeft ตรวจสอบว่าหมดเวลาหรือยัง และอัปเดต UI

### คำถาม 3.2

เหตุใดจึงต้องมี timerInterval เป็น global variable ถ้าไม่มี app จะเป็นยังไง

**คำตอบ:**
เพื่อใช้ clearInterval() หยุด timer ถ้าไม่มีจะหยุด timer ไม่ได้

### คำถาม 3.3

ถ้าผู้ใช้คลิก “เริ่ม” 2 ครั้งติดต่อกัน จะเกิดอะไรขึ้น มีวิธีแก้หรือไม่

**คำตอบ:**
จะเกิด timer ซ้อนหลายตัว
แก้โดยเช็ค state.isRunning ก่อนเริ่ม

## ส่วนที่ 4: DOM & UI

### คำถาม 4.1

ฟังก์ชัน updateDisplay() ทำอะไร ต้องเรียกจากที่ไหนบ้าง

**คำตอบ:**
ใช้แสดงเวลา phase progress bar และสถานะปุ่ม
ต้องเรียกทุกครั้งที่ state เปลี่ยน

### คำถาม 4.2

formatTime() ใช้ padding ด้วย padStart(2, "0") เพื่ออะไร ถ้าไม่มี timer จะแสดง 5:3 แทน 05:03 ได้หรือไม่

**คำตอบ:**
เพื่อให้เลขมี 2 หลัก อ่านง่าย ถ้าไม่มีจะเป็น 5:3 ซึ่งอ่านยาก

### คำถาม 4.3

Progress bar คำนวณเปอร์เซ็นต์ยังไง เขียนสูตรออกมา

**คำตอบ:**
progress = (totalTime - timeLeft) / totalTime \* 100

## ส่วนที่ 5: Events & Controls

### คำถาม 5.1

ปุ่มควบคุมมีอะไรบ้าง แต่ละปุ่มเรียกฟังก์ชันไหน

**คำตอบ:**

- Start → `startTimer()`
- Pause → `startTimer()`
- Reset → `resetTimer()`

---

### คำถาม 5.2

ทำไม Pause ต้องหยุด timer ด้วย `clearInterval()` หากไม่ทำจะเป็นอย่างไร

**คำตอบ:**  
timer จะยังเดินต่อแม้หยุด

---

### คำถาม 5.3

Reset button ควรตั้งค่ากลับเป็นอะไร

**คำตอบ:**

- `timeLeft = workDuration`
- `phase = work`
- `rounds = 1`
- `clearInterval()`

---

## ส่วนที่ 6: Notifications & Sound

### คำถาม 6.1

ฟังก์ชัน `playSound()` ใช้เทคนิคอะไรในการสร้างเสียง

**คำตอบ:**  
Web Audio API

---

### คำถาม 6.2

ทำไม notification ควร work/break ต่างกันอย่างไร เสียง alarm ที่ดีควรเป็นยังไง

**คำตอบ:**  
Work = เสียงต่ำ  
Break = เสียงสูง  
เพื่อแยกสถานะโดยไม่ต้องดูจอ

---

### คำถาม 6.3

ถ้าต้องการเพิ่ม Desktop Notification ด้วย Browser Notification API จะแก้ไขยังไง

**คำตอบ:**

```js
new Notification("Break Time!");
```

## ส่วนที่ 7: Progress Tracking & Stats

### คำถาม 7.1

Stats ต้องติดตามข้อมูลอะไร

**คำตอบ:**

- จำนวน Pomodoros
- เวลารวม
- จำนวน Long Break

---

### คำถาม 7.2

ตำแหน่งที่ดีที่สุดในการอัปเดต stats คือที่ไหน

**คำตอบ:**  
ตอนจบ Work phase

---

### คำถาม 7.3

วิธีการบันทึก stats ไว้ใน LocalStorage ได้อย่างไร

**คำตอบ:**

```js
localStorage.setItem("stats", JSON.stringify(stats));
```

---

## ส่วนที่ 8: Bug Detection

### คำถาม 8.1

ถ้า timer กำลังเดินอยู่ แล้วผู้ใช้เปิด DevTools ขนาดใหญ่ timer จะยังคงเดินต่อหรือไม่

**คำตอบ:**  
ยังเดินแต่ช้าลงเพราะ browser throttling

---

### คำถาม 8.2

ถ้า completePhase() เรียก ในขณะที่ timer ยังวิ่งอยู่ จะเกิด memory leak ได้หรือไม่

**คำตอบ:**  
เกิดได้ถ้าไม่ clearInterval()

---

### คำถาม 8.3

ใน mobile ถ้าผู้ใช้ล็อก screen ขณะ timer เดิน timer จะหยุดหรือยังคงเดิน วิธีแก้คืออะไร

**คำตอบ:**  
มักหยุดเพราะ tab inactive แก้ด้วย timestamp check หรือ Web Worker

---

## ส่วนที่ 9: Architecture & Code Quality

### คำถาม 9.1

ถ้าต้องการแยก Timer logic ออกจาก UI ควรสร้าง class อย่างไร

**คำตอบ:**  
สร้าง class Timer แยก state และ logic จาก DOM

---

### คำถาม 9.2

Functions ที่มีมากควรจัดไว้ใน object เพื่อจัดการได้ดีขึ้นหรือไม่

**คำตอบ:**  
ควร เพื่อลด global variables

---

### คำถาม 9.3

Code reusability - ส่วนไหนของโค้ดสามารถทำให้เป็น utility functions ได้

**คำตอบ:**

- formatTime
- playNotification
- showNotification

---

## ส่วนที่ 10: Enhancements

### คำถาม 10.1

วิธีเพิ่ม Dark Mode ควรแก้ไข CSS/JS ส่วนไหนบ้าง

**คำตอบ:**  
เพิ่ม class dark-mode แล้วสลับ CSS

---

### คำถาม 10.2

วิธีบันทึกประวัติการใช้งาน (session history) คืออะไร

**คำตอบ:**  
เก็บ array ของ sessions แล้ว save localStorage

---

### คำถาม 10.3

วิธีเพิ่ม Keyboard Shortcuts (Space = Start/Pause, R = Reset) ควรใช้ event ไหน

**คำตอบ:**  
document.addEventListener("keydown", e => {})

# Weather App

## ส่วนที่ 1: Fetch API & HTTP Requests

### คำถาม 1.1

Fetch API คืออะไร ความแตกต่างระหว่าง Fetch API และ XMLHttpRequest คืออะไร

Fetch API คือ API สำหรับส่ง HTTP request ไปยัง server และรับข้อมูลแบบ Promise

ความแตกต่าง:

| Fetch API          | XMLHttpRequest |
| ------------------ | -------------- |
| ใช้ Promise        | ใช้ callback   |
| โค้ดอ่านง่าย       | โค้ดยุ่ง       |
| รองรับ async/await | ไม่รองรับ      |
| เขียนสั้น          | เขียนยาว       |

### คำถาม 1.2

โค้ดนี้ทำอะไร อธิบายการทำงานแต่ละขั้นตอน

```js
fetch(url)
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));
```

- คำตอบ:

- fetch(url) → ส่ง HTTP request ไปยัง API

- response.json() → แปลง response เป็น JSON

- console.log(data) → แสดงข้อมูล

- .catch() → จับ error

### คำถาม 1.3

ถ้า API response ล้มเหลว (network error) จะถูก handle ที่ไหน `.catch()` จะจับได้หรือไม่

**คำตอบ:**

- หากเกิด **network error** (เช่น ไม่มีอินเทอร์เน็ต, server ปิด) → Promise จะ reject → `.catch()` จับได้
- แต่ถ้าเป็น **HTTP error** เช่น 404 หรือ 500 → `fetch()` จะยังถือว่าสำเร็จ และ `.catch()` จะไม่ทำงาน

ดังนั้นต้องตรวจเองด้วย

```js
if (!response.ok) {
  throw new Error("Request failed");
}
```

## ส่วนที่ 2: Geocoding API

### คำถาม 2.1

Geocoding API ทำหน้าที่อะไร ทำไมจึงต้องใช้ก่อนเรียก Weather API

**คำตอบ:**  
แปลงชื่อเมือง → latitude/longitude  
Weather API ต้องใช้พิกัด จึงต้องเรียกก่อน

---

### คำถาม 2.2

When user searches “Bangkok” ควรส่ง request ไปที่ endpoint ไหนก่อน ได้ข้อมูลอะไรจาก response

**คำตอบ:**  
เรียก Geocoding API  
ได้ชื่อประเทศ และพิกัด lat/lon

---

### คำถาม 2.3

ถ้า user ค้นหาเมือง “Nonthaburi” ซึ่งชื่อเดียวกับเมืองอื่น app จะตัดสินใจอย่างไร

**คำตอบ:**  
เลือก result แรกจาก API (อันดับความแม่นยำสูงสุด)

---

## ส่วนที่ 3: Weather Data & Parameters

### คำถาม 3.1

Weather API ต้องการ parameters อะไรบ้าง

**คำตอบ:**  
latitude, longitude, current, hourly, timezone

---

### คำถาม 3.2

Parameters นี้ request ข้อมูลอะไร ทำไมต้องใช้ weather_code

```js
const params =
  "?latitude=13.7&longitude=100.5&current=temperature_2m,humidity,weather_code";
```

**คำตอบ:**  
ดึงอุณหภูมิ ความชื้น และรหัสสภาพอากาศ  
weather_code ใช้แปลงเป็น icon/emoji

---

### คำถาม 3.3

ความแตกต่างระหว่าง current weather และ hourly forecast คืออะไร

**คำตอบ:**  
current = ตอนนี้  
hourly = ล่วงหน้าเป็นช่วงเวลา

---

## ส่วนที่ 4: Async/Await Pattern

### คำถาม 4.1

ทำไมจึงใช้ async/await แทน `.then().catch()`

```js
async function getWeather(city) {
  try {
    const response = await fetch(url);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
  }
}
```

**คำตอบ:**  
อ่านง่าย เหมือน synchronous และจัดการ error ง่าย

---

### คำถาม 4.2

`await` ทำอะไร ถ้าไม่ใช้ code จะเป็นยังไง

**คำตอบ:**  
รอ Promise เสร็จ  
ไม่ใช้จะได้ Promise แทนข้อมูล

---

### คำถาม 4.3

`try-catch` block ใช้เพื่ออะไร

**คำตอบ:**  
จับ error จาก async operations

---

## ส่วนที่ 5: DOM Manipulation

### คำถาม 5.1

เมื่อได้ข้อมูล weather มา app ต้องแสดงผล element ใดบ้าง

**คำตอบ:**  
เมือง อุณหภูมิ ความชื้น ลม ความกดอากาศ การมองเห็น

---

### คำถาม 5.2

Loading spinner ปรากฏในไหน เมื่อไหร่ควรแสดง/ซ่อน

**คำตอบ:**  
แสดงตอน fetch  
ซ่อนเมื่อโหลดเสร็จ

---

### คำถาม 5.3

ถ้าต้องอัปเดต temperature display ทุก 10 นาที ควรใช้ setInterval() หรือ setTimeout()

**คำตอบ:**  
setInterval()

---

## ส่วนที่ 6: Data Storage (LocalStorage)

### คำถาม 6.1

LocalStorage ใช้เพื่ออะไร บันทึก recent cities ยังไง

```js
localStorage.setItem("recentCities", JSON.stringify(cities));
```

**คำตอบ:**  
เก็บข้อมูลใน browser

## ส่วนที่ 7: Error Handling & Edge Cases

### คำถาม 7.1

ถ้า user ค้นหาเมืองที่ไม่มี (เช่น “XYZ”) app จะแสดง error อย่างไร

**คำตอบ:**  
แสดง error message จาก API ว่าไม่พบเมือง

---

### คำถาม 7.2

ถ้า network ไม่มี (offline) fetch จะ throw error หรือ return success

**คำตอบ:**  
throw error แล้วไปเข้า catch

---

### คำถาม 7.3

เมื่อ hover หรือ click ที่ recent city button โปรแกรมจะทำอะไร

**คำตอบ:**  
เรียก `fetchWeather()` เพื่อโหลดข้อมูลเมืองนั้นใหม่

---

## ส่วนที่ 8: Weather Display

### คำถาม 8.1

Weather code 0 = Clear sky, 1 = Partly cloudy, 80 = Drizzle… เลือก icon/emoji ยังไง

**คำตอบ:**  
ใช้ mapping ตาราง `weather_code → emoji`

---

### คำถาม 8.2

ความแตกต่างระหว่าง อุณหภูมิ (°C), ความชื้น (%), ความเร็วลม (m/s) คืออะไร

**คำตอบ:**  
°C = ความร้อนอากาศ  
% = ปริมาณไอน้ำในอากาศ  
m/s = ความเร็วลม

---

### คำถาม 8.3

Hourly forecast แสดง 24 ชั่วโมง ต้องเลือก element ไหนจาก response

**คำตอบ:**  
`data.hourly.temperature_2m`

---

## ส่วนที่ 9: Responsive Design & Mobile

### คำถาม 9.1

ใน mobile screen weather card ควรมี layout อย่างไร

**คำตอบ:**  
จัดเรียงแนวตั้ง (vertical)

---

### คำถาม 9.2

เมื่อผู้ใช้ rotate device grid/flex ควรตัดสินใจอย่างไร

**คำตอบ:**  
ปรับ layout ตามความกว้างหน้าจอ (media query)

---

### คำถาม 9.3

Input field และ button บน mobile ต้องมี font size เท่าไร

**คำตอบ:**  
อย่างน้อย 16px เพื่อแตะง่าย

---

## ส่วนที่ 10: Code Architecture & Enhancement

### คำถาม 10.1

ถ้าต้องสร้าง Weather class เพื่อจัดการ logic อย่างไร

```js
class WeatherApp {
  async searchCity(cityName) {}
  async fetchWeather(lat, lon) {}
  displayWeather(data) {}
}
```

**คำตอบ:**
สร้าง class แยก logic API ออกจาก UI

---

### คำถาม 10.2

วิธีเพิ่ม Favorite Cities feature ยังไง ต้องแก้ไข HTML/CSS/JS ส่วนไหนบ้าง

**คำตอบ:**
เพิ่มปุ่ม favorite และเก็บใน LocalStorage

---

### คำถาม 10.3

วิธีเพิ่ม Dark Mode ด้วย CSS variables ได้อย่างไร

**คำตอบ:**
สลับ class แล้วเปลี่ยนค่า CSS variables

