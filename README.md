# Jirawat Boonsaard · Portfolio

A pixel-game style portfolio for **Jirawat Boonsaard**, an IT student at Maejo University and mobile developer intern (Flutter & Dart) at Fakduai Logistics and Digital Platform.

**Live site:** https://portfolioweb-ruddy.vercel.app

![Portfolio share card](og.png)

## What's on the page

| Section | What you can do |
| --- | --- |
| Loading screen | Watch the pixel character load the site, or press any key to skip |
| Title screen | Switch character classes (Mobile, Backend, Frontend, Database, Tester) |
| Build scene | Scroll to assemble a phone pixel by pixel, then see a sample Robot Framework test run |
| Status | About me, motto and a character sheet |
| Inventory | Click a skill to see where it was used. Arrow keys work too |
| Hangar | Snap five skill parts onto the JRW-01 mecha to power it up, then launch it |
| Quest log | Try clickable demos of the School Homework Monitoring System and the Movie Review Web Platform |
| Save points | Education and internship timeline |
| Contact | Email, phone, GitHub, Facebook and a downloadable CV |

Also included:

- **Haru**, a chibi guide in the bottom-right corner who gives a tip for each section
- A Thai / English switch for the whole page
- Pixel scene changes when jumping between sections, and pixel seams that break apart as you scroll
- A layout that works on phones (tested at 375 px wide)

## Projects shown

- **School Homework Monitoring System** ([repo](https://github.com/Jrw080347/SchoolSystem)): Java 17, Spring Boot 3.2, Next.js 14, TypeScript, Tailwind CSS, MySQL 8, JWT
- **Movie Review Web Platform** ([repo](https://github.com/Jrw080347/MovieReviewWeb)): Java 21, Spring Boot 3.4, JSP + JSTL, Spring Data JPA, MySQL, Bootstrap

The demos on the page are front-end mock-ups with made-up sample data. They are not connected to the real systems.

## How it's built

- A single `index.html` with plain HTML, CSS and JavaScript. No framework and no build step
- Pixel art (the character, the JRW-01 mecha, the phone scene) is drawn in code as SVG
- Fonts: [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) and [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) from Google Fonts. Large Thai headings use [Silver](https://poppyworks.itch.io/silver) by Poppy Works (CC BY 4.0); Thai body text stays in Chakra Petch for readability. Silver is subset to the Thai block in `fonts/silver-thai.woff`, with tone marks lifted above upper vowels
- Colour theme: flame orange `#FF5500`, jet black `#0D0D0D` and white

```
.
├── index.html               # the whole site
├── cv/                      # downloadable CV (PDF)
├── fonts/                   # Thai subset of the Silver pixel font
├── favicon.svg              # browser tab icon
├── apple-touch-icon.png     # iPhone home-screen icon
└── og.png                   # link preview card (1200 × 630)
```

## Run it locally

Any static file server works. With Python:

```bash
python -m http.server 5173
```

Then open http://localhost:5173.

## Deploy

The site deploys on [Vercel](https://vercel.com) from the `main` branch. Every push to `main` publishes a new version automatically.

---

### ภาษาไทย

เว็บพอร์ตโฟลิโอสไตล์เกมพิกเซลของ **จิรวัฒน์ บุญสอาด** นักศึกษาเทคโนโลยีสารสนเทศ มหาวิทยาลัยแม่โจ้ และนักศึกษาฝึกงานตำแหน่ง Mobile Developer (Flutter & Dart) ที่ บริษัท ฝากด้วย โลจิสติกส์ แอนด์ ดิจิทัล แพลตฟอร์ม จำกัด

- เปิดดูเว็บได้ที่ https://portfolioweb-ruddy.vercel.app
- เว็บทั้งหมดอยู่ในไฟล์ `index.html` ไฟล์เดียว เขียนด้วย HTML, CSS และ JavaScript ล้วน ไม่ต้อง build
- สลับภาษาไทยและอังกฤษได้ทั้งหน้า มีเกมประกอบหุ่น JRW-01 เดโมโปรเจกต์ที่กดเล่นได้ และไกด์ฮารุคอยแนะนำ
- เดโมในหน้าเว็บใช้ข้อมูลตัวอย่างสมมติ ไม่ได้เชื่อมกับระบบจริง
