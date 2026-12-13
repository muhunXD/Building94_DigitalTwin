# อาคาร 94 · 3D Digital Twin Viewport (Week 03)

เว็บ 3D Digital Twin ของอาคารปฏิบัติการวิทยาศาสตร์การกีฬา (อาคาร 94) มจพ.
พัฒนาต่อจากโมเดล `.glb` ของ Week 02 ด้วย **Three.js r183** เป็นไฟล์เดียว (`index.html`)
ไม่ต้อง build ไม่ต้องติดตั้งอะไร และไม่พึ่ง CDN เพราะรวมไลบรารีไว้ในโฟลเดอร์ `lib/` แล้ว

## โครงสร้างไฟล์

```
index.html              ← โค้ดทั้งหมด (HTML + CSS + JS module)
models/building94.glb   ← โมเดลจาก Week 02 (19 ชิ้นส่วน, 15,958 สามเหลี่ยม, Draco + WebP)
lib/three/              ← three.module.js + addons ที่ใช้ (GLTFLoader, DRACOLoader, OrbitControls, RoomEnvironment, CSS2DRenderer)
lib/draco/              ← ตัวถอดรหัส Draco
.nojekyll               ← ให้ GitHub Pages เสิร์ฟไฟล์ตรง ๆ
```

## สรุปการทำงานตามโจทย์ 4 ข้อ

### 1. Lighting & Renderer
- `renderer.outputColorSpace = THREE.SRGBColorSpace` และ tone mapping แบบ `ACESFilmicToneMapping`
- แสงรอบทิศจาก `RoomEnvironment` แปลงผ่าน `PMREMGenerator` แล้วตั้งเป็น `scene.environment`
- `DirectionalLight` เปิด `castShadow` และปรับกล้องเงาให้พอดีกับขนาดโมเดลอัตโนมัติ (`fitSunShadow()`)
- ชิ้นส่วนทึบตั้ง `castShadow` / `receiveShadow` ส่วนชิ้นโปร่งใส (ตาข่าย กระจก) ไม่สร้างเงา
- โหมดกลางคืน: ลดแสงอาทิตย์และ environment แล้วเปิด `SpotLight` 4 ดวงที่เสาไฟ

### 2. Calibration & Pivot
- `Box3().setFromObject()` วัดขนาดจริงของโมเดล (หน่วยเมตร) แล้ว
  - ย่อขยายให้ด้านยาวสุด = 20 units (`TARGET_SIZE`)
  - เลื่อนให้กึ่งกลางอยู่ที่จุด (0, 0) และฐานวางบนพื้น y = 0
- สร้าง `THREE.Group` เป็น **pivot ของแต่ละชิ้นส่วน** วางที่จุดกึ่งกลางของ bounding box ของชิ้นนั้น
  แล้วใช้ `pivot.attach(mesh)` ย้ายชิ้นส่วนเข้าไปโดยตำแหน่งในโลกไม่เปลี่ยน
  ผลคือเมื่อหมุน pivot ชิ้นส่วนจะหมุน **รอบแกนของตัวเอง** ไม่ใช่รอบจุดกำเนิดของฉาก
- ตัวอย่างการใช้งาน pivot:
  - ปุ่ม **"หมุน 90° รอบแกนตัวเอง"** และ **"ยกขึ้น/ลง"** ในแผงชิ้นส่วนที่เลือก
  - แถบ **Exploded view** ยกแต่ละชิ้นแยกตามชั้น (พื้นดิน → เสา → พื้นสนาม → รั้ว → เสาไฟ)
  - สวิตช์ **Turntable** หมุนทั้งอาคารผ่าน Group ชั้นบนสุด

### 3. Camera & Spatial UI
- สลับกล้อง **Perspective** (`PerspectiveCamera`) และ **Isometric** (`OrthographicCamera` ที่มุม 45° / 35.264°)
  โดยใช้ `OrbitControls` ตัวเดียวกัน (ในโหมด Isometric ล็อกการหมุนเพื่อคงมุมไอโซเมตริก)
- **ป้ายสถานะ HTML** สร้างด้วย `CSS2DRenderer` + `CSS2DObject` ผูกไว้กับ pivot ของชิ้นส่วน
  ป้ายจึงลอยตามพิกัด 3D และขยับตามเมื่อชิ้นส่วนถูกยกหรือหมุน (ข้อมูลในป้ายเป็นข้อมูลจำลอง มีป้าย SIM กำกับ)
- **ปุ่มโฟกัส** (ภาพรวม, สนาม, ทางลาด, ป้ายชื่อ, ฟิตเนส, อัฒจันทร์, เสาไฟ, แกนบันได) ใช้ `Vector3.lerp()`
  เลื่อนทั้งตำแหน่งกล้องและ `controls.target` อย่างนุ่มนวลทุกเฟรม (และ lerp ค่า zoom ในโหมด Isometric)
  ถ้าผู้ใช้ลากกล้องระหว่างทาง การเลื่อนจะหยุดทันที

### 4. Raycasting
- `Raycaster.setFromCamera()` ใช้ได้ทั้งสองกล้อง แยก "คลิก" กับ "ลากหมุน" ด้วยระยะเมาส์ไม่เกิน 5 px
- เมาส์ชี้ = ไฮไลต์สีน้ำเงิน, คลิก = ไฮไลต์สีเขียว + กรอบ `BoxHelper`
- แผง **ชิ้นส่วนที่เลือก** แสดงชื่อไทย/อังกฤษ ขนาดจริง (เมตร) จำนวนสามเหลี่ยม วัสดุ
  **จุดที่คลิก (แปลงกลับเป็นเมตร)** ตำแหน่ง pivot และมุมหมุน พร้อมปุ่ม โฟกัส / หมุน / ยก / ซ่อน / รีเซ็ต
- แผง **สรุปโมเดล** แสดงจำนวนชิ้นส่วน สามเหลี่ยมทั้งหมด ขนาดจริง scale จาก Box3 draw calls และ FPS

## วิธีใช้
| การกระทำ | ผลลัพธ์ |
|---|---|
| ลากเมาส์ซ้าย | หมุนกล้อง (Perspective) |
| คลิกขวา / ลากสองนิ้ว | เลื่อนกล้อง |
| ล้อเมาส์ | ซูม |
| คลิกชิ้นส่วน / ป้ายสถานะ | เลือกชิ้นส่วน |
| `F` | โฟกัสชิ้นส่วนที่เลือก |
| `Esc` | ยกเลิกการเลือก |

## รันในเครื่อง
เปิดผ่าน local server เท่านั้น (ดับเบิลคลิก index.html จะโหลด module ไม่ได้):

```bash
python -m http.server 8000
# แล้วเปิด http://localhost:8000
```

## Deploy บน GitHub Pages
1. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ขึ้น repo (ให้ `index.html` อยู่ชั้นบนสุด)
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save
3. รอ 1–2 นาที เว็บจะอยู่ที่ `https://<username>.github.io/<repo>/`

## หมายเหตุ
- ขนาดอาคารเป็นค่าประมาณจากภาพอ้างอิง (ดู README ของ Week 02)
- ข้อมูลในป้ายสถานะ (จำนวนผู้เล่น อุณหภูมิ ผู้ชม) เป็น **ข้อมูลจำลอง** สำหรับสาธิต Digital Twin
- Three.js © three.js authors, MIT License (`lib/three/LICENSE`)
