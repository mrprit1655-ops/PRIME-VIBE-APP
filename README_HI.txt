PRIME VIBE v1.2 — ADMIN + SALON OWNER UPDATE

IS UPDATE MEIN:
1. Salon Owner login ke baad approved salon ka workspace dikhega.
2. Owner apne salon ki Bookings aur Orders dekh sakta hai.
3. Owner Booking/Order status Pending, Confirmed, Completed ya Cancelled kar sakta hai.
4. Owner apne salon ke Services aur Products add/delete kar sakta hai.
5. Super Owner Admin dashboard mein Salon Accounts list bhi dikhegi.
6. APK workflow version 1.2 (versionCode 3) par bump kiya gaya hai.

GITHUB UPLOAD:
- ZIP extract karein.
- PRIME-VIBE-APP-main folder ke andar ki sabhi files/folders repository ke main branch root mein upload/replace karein.
- Commit changes karein. GitHub Actions mein PRIME VIBE APK Build run hoga.
- Build successful hone par PRIME-VIBE-APK artifact download karke install karein.

FIREBASE RULES:
- FIRESTORE_RULES_SECURE_REVIEW.txt proposed rules hain.
- Live Rules ka backup liye bina paste/publish na karein.
- Pehle test project ya controlled test accounts se verify karein.
- Rules mein Super Owner UID aur admins/{uid} allow-list ka model hai.
- Salon Owner ke liye salonStaff/{uid} document mein active:true aur salonId match hona chahiye.
- Purane bookings jisme customerUid nahi hai, customer ki personal history mein nahi dikhenge.

TEST CHECKLIST:
A. Super Owner: Admin login, salon list, bookings, orders, services, products.
B. Salon Owner: approved account login; sirf apne salon ke bookings/orders/services/products.
C. Customer: login karke booking; customerUid uski Firebase UID ke barabar save ho.
D. Customer history: customer sirf apne UID ke records read kare.
E. Doosre salon ke owner se pehle salon ka data read/update karke dekhein — access deny hona chahiye.

LIMITATIONS:
- Ye source-code package hai; live Firebase ya Android device test yahan se nahi hua.
- Product image upload abhi included nahi hai.
- UPI checkout payment gateway nahi hai; payment option/order request hi hai.
