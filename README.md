# Tasveer Photography Studio — Client Guide

Ye website client ko bechne ke liye tayyar hai.

## Naam, number aur qeematein badalna
1. `index.html` kholein.
2. Neeche `<script>` mein `CONFIG` wala hissa dhundein (wahan likha hai: CLIENT DATA).
3. Wahan badlein:
   - `businessName` — business ka naam
   - `whatsapp` — client ka WhatsApp number, mulk code ke saath (maslan 923001234567)
   - `services` — har service ka naam, `price` (Rs mein) aur `mins` (andaza waqt)
4. Page par dikhne wala naam badalne ke liye purane naam ko naye naam se Find & Replace kar dein.
5. WhatsApp number jo page par likha dikhta hai (0305 8545286) wo bhi Find & Replace se client ke number se badal dein.

## Sample data
Rate list aur package par "Sample" likha hai. Client ka asal data dalne ke baad ye lafz hata sakte hain.

## Booking kaise ati hai
Customer form bhar kar button dabata hai, booking seedha client ke WhatsApp par jati hai. Saath wali slip mein total khud update hota hai.

## Publish karna
`index.html` kisi bhi hosting (CodeAIBC, Netlify, Cloudflare Pages) par upload kar dein. Koi server ya database nahi chahiye.
