# WBSLST Geography (IX–X & XI–XII) Pro — Full-Stack Package

এই প্যাকেজে **WBSLST ভূগোল (নবম–দশম ও একাদশ–দ্বাদশ উভয় সিলেবাস)** এবং **পশ্চিমবঙ্গের ক্লাস ৯–১০ (WBBSE) ও ১১–১২ (WBCHSE) পাঠ্যপুস্তক** সহ সম্পূর্ণ **Frontend + Backend + Database + JWT Authentication** দেওয়া আছে:

## প্রধান বৈশিষ্ট্যসমূহ
- **📚 Smart Study Room (WB পাঠ্যপুস্তক ৯–১২):** নবম শ্রেণি (WBBSE — ৯ অধ্যায়), দশম শ্রেণি (WBBSE — ৬ অধ্যায়), একাদশ শ্রেণি (WBCHSE Sem 1 & 2 — ৬ ইউনিট) এবং দ্বাদশ শ্রেণি (WBCHSE Sem 3 & 4 — ৬ ইউনিট)—মোট **২৭টি অধ্যায়** সার্চ ও প্রিন্ট/PDF সুবিধাসহ।
- **📘 WBSLST ১০ ইউনিটের পূর্ণাঙ্গ ই-বুক:** ভূ-গাঠনিক, ভূমিরূপ, ভৌগোলিক চিন্তাধারা, জলবায়ু, সমুদ্রবিদ্যা, জীব ও পরিবেশ, অর্থনৈতিক, জনসংখ্যা ও বসতি, ভারত ও পশ্চিমবঙ্গ এবং মানচিত্রাঙ্কন-GIS।
- **🎯 অনুশীলন, ৩য় SLST, PYQ (২০১৬ ও ২০২৫) ও ৬০ নম্বরের মক টেস্ট:** IX–X এবং XI–XII উভয় স্তরের প্রশ্ন ও ব্যাখ্যাসহ।
- **🔬 Geography Theory & Practical Lab:** বায়ুমণ্ডল স্তর সিমুলেটর, দ্রাঘিমা ও স্থানীয় সময় ক্যালকুলেটর, RF স্কেল কনভার্টার, পাতসংস্থান, ডেভিস ক্ষয়চক্র, কোপেন ডিকোডার, ওয়েবার MI ক্যালকুলেটর ও জনবিবর্তন মডেল (DTM)।

## ১. Frontend (`frontend/` — GitHub Pages)
- `frontend/` ফোল্ডারের সব ফাইল আপনার `PR-SLST-GEOGRAPHY` GitHub রিপোজিটরির রুটে আপলোড করুন।

## ২. Backend + Database + Auth (`backend/` — Render / Local)
- লোকাল চালাতে: `cd backend && npm install && npm start` (অটোমেটিক `local_database.json` তৈরি হয়ে `http://localhost:4000`-এ চলবে)।
- ক্লাউডে চালাতে: `backend/` ফোল্ডারটি Render.com-এ কানেক্ট করে `DATABASE_URL` এবং `JWT_SECRET` সেট করুন।
