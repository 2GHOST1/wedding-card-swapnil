# Swapnil weds Palak: digital wedding card

Yeh card GitHub Pages par free mein chalta hai. Sab kuch isi folder mein hai, build ki zaroorat nahi.

## 1. GitHub par daalo

GitHub par ek nayi **public** repository banao, naam `wedding-card`, README ke bina. Phir is folder ke andar terminal kholo:

```bash
git init -b main
git add -A
git commit -m "Wedding card"
git remote add origin https://github.com/YOUR-USERNAME/wedding-card.git
git push -u origin main
```

## 2. Pages on karo (sirf ek baar)

Repository mein **Settings > Pages > Build and deployment > Source** mein **GitHub Actions** chuno.

## 3. Gaana chuno aur deploy karo

1. **Actions** tab kholo, **Deploy wedding card** chuno, **Run workflow** dabao.
2. **Choose the song** mein gaana chuno.
3. Hara **Run workflow** dabao. Ek do minute mein card yahan live hoga:

`https://YOUR-USERNAME.github.io/wedding-card/`

Gaana badalna ho ya kuch edit kiya ho, to yahi step dobara chalao. Sirf push karne se site update nahi hoti.

### Apna gaana lagana

1. MP3 ko `songs` folder mein daalo, naam simple rakho, jaise `our-song.mp3`, aur push karo.
2. Run workflow mein **my own file** chuno aur neeche `our-song.mp3` likho.
3. **Start the song at this second** mein likho ki gaana kahan se shuru ho, jaise `42`.

Public site par wahi gaana lagao jise use karne ka haq aapke paas ho. Film ya label ke gaane ke liye licence chahiye hota hai, warna GitHub site hata sakta hai.

## Kya kahan badle

| Kya | File |
| --- | --- |
| Venue ka exact Google Maps link | `config.js`, `mapLink` |
| Phone numbers chhupana | `config.js`, `showPhoneNumbers: false` |
| Photos | `assets/photo1.webp` se `photo4.webp`, same naam se replace karo |
| Naam, timings, likhawat | `index.html` |
| iPhone ka calendar event | `save-the-date.ics` |

## Dhyan rahe

- Public repository aur site ko koi bhi dekh sakta hai: photos, parents ke naam aur phone numbers bhi. Card Google search mein na aane ke liye kehta hai (`noindex`), par link jiske paas hai woh khol sakta hai.
- Shaadi ke baad hatana ho to **Settings > Pages** se site unpublish karo ya repository delete kar do.

Three.js (MIT) aur Cinzel, Cormorant Garamond, Pinyon Script fonts (SIL Open Font License) use hue hain. Songs folder ka music isi card ke liye banaya gaya hai.
