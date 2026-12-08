Foodel PWA + Share Buttons — GitHub upload guide (20 Nov 2026)
===============================================================
Ye zip me 8 files hain. GitHub par foodel repo me har file ko uski jagah par upload karo:

1. index.html              -> repo ki ROOT me (purani index.html ko replace karo)
   (78,817 bytes — Share buttons + PWA dono isme hain)
2. manifest.json           -> ROOT me
3. sw.js                   -> ROOT me
4. privacy-policy.html     -> ROOT me
5. icon-192.png            -> icons/ folder me (folder nahi hai to banao)
6. icon-512.png            -> icons/ folder me
7. icon-maskable-512.png   -> icons/ folder me
8. assetlinks.json         -> .well-known/ folder me (folder nahi hai to banao)

Upload ke baad: Netlify -> foodelive site -> Deploys -> Trigger deploy.
Phir live site par check karo: https://foodelive.netlify.app/.well-known/assetlinks.json khulna chahiye.
