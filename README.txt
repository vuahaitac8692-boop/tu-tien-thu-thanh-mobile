TU TIEN THU THANH - CLOUD EDITION (based on mobile V1.3)

FILES
- index.html: GitHub Pages frontend.
- worker.js: Cloudflare Worker API (email/password, player saves, shop, wallet, admin).
- schema.sql: Cloudflare D1 schema.
- wrangler.toml: Wrangler config; replace database_id.

FEATURES IN THIS BUILD
- Email registration/login. Passwords are PBKDF2-SHA256 hashed (100,000 iterations); API sessions are HMAC-SHA256 tokens.
- Player role by default. The email configured as ADMIN_EMAIL can become Admin only when registration password exactly matches ADMIN_BOOTSTRAP_PASSWORD.
- Admin can search players and grant gold/diamonds. Admin actions are written to admin_logs; transactions are recorded.
- Player progress is synced to D1. Existing browser progress is migrated on first login, including current gold/jade balances.
- Level-up grants 3 unallocated attribute points per level. Players manually distribute STR/AGI/INT/VIT. No automatic allocation.
- Shop: per-player persistent rotating gear offers; refresh costs 500 gold; Common/Rare/Epic gear uses gold; Legendary/Mythic/Immortal gear uses diamonds. Purchased gear is saved in inventory and carries stat modifiers applied when equipped.
- Temporary elixirs: same-type duration stacks; potency does not stack. Different buff types can coexist. Buff timestamps are server-side.
- Diamond rewards: boss +5, survival milestone +3, story clear +10. Daily limits per source are enforced by Worker: boss 20 claims, survival 5, stage 10.

DEPLOY CLOUDFLARE
1. Install Wrangler: npm install -g wrangler
2. Login: wrangler login
3. Create D1: wrangler d1 create tu-tien-thu-thanh
4. Copy returned database_id into wrangler.toml.
5. Create tables: wrangler d1 execute tu-tien-thu-thanh --remote --file=schema.sql
6. Set secrets (replace values):
   wrangler secret put JWT_SECRET
   Use a long random string (at least 32 characters).
   wrangler secret put ADMIN_EMAIL
   Enter the exact admin email address.
   wrangler secret put ADMIN_BOOTSTRAP_PASSWORD
   Enter a strong one-time initial admin password (at least 8 characters).
7. Deploy: wrangler deploy
8. Register the Admin account first using that exact email and bootstrap password. Then register ordinary player accounts. Change the admin password after first login is not currently supported in this prototype; protect the bootstrap secret and rotate it in Cloudflare after Admin registration (remove ADMIN_BOOTSTRAP_PASSWORD secret if desired; the account role remains Admin).

PUBLISH FRONTEND
1. Upload index.html to the root of the GitHub Pages repository (replace old index.html).
2. Open the game, click Tài khoản. On the first use, enter the deployed Worker URL and click “Lưu URL Worker”. The URL is stored in this browser/device and is reused on later visits.
3. Register/login. Select “Lưu tài khoản” to remember the email on this device. Passwords are not stored by the game; use the browser password manager if you want password autofill.
4. To change the Worker endpoint later, use “Đổi URL Worker” in the account panel.
3. On first login, local V1.3 progress is migrated to the account. After that, the D1 save is the account's progress source.

IMPORTANT LIMITATIONS / NEXT HARDENING
- This remains a browser prototype; combat simulation is client-side. Wallet, shop purchases, account roles and reward claims are checked in Worker, but a production multiplayer economy should move combat outcome validation and drop calculations fully server-side.
- Worker currently uses permissive CORS (*) for GitHub Pages compatibility. Restrict Access-Control-Allow-Origin to the exact GitHub Pages/custom domain before public production.
- Set a strong JWT_SECRET and keep all Cloudflare secrets private. Never put secrets in index.html or GitHub.
- Password reset, email verification, rate limiting, admin revoke/lock UI, and full transaction history UI are not included yet.

ECONOMY RULES
- Gold: normal monster kill +12, boss +1,000 (claimed through authenticated API with unique event ID and daily caps).
- Diamonds: boss +5, survival milestone +3, story completion +10. Diamond claims are authenticated, deduplicated and daily capped by source.
- Shop purchase level requirements are checked by Worker; the browser cannot choose a lower price or currency.
- Note: game progression/wave and attributes are saved to player_data; wallet changes use separate server-side endpoints.

EQUIPMENT SHOP UPDATE
- Shop offers are saved in player_data; refreshing charges 500 gold and persists the new offers.
- Purchased gear is added to inventory with slot and stat modifiers. Equip/unequip recalculates attack, max HP, defense, and attack speed; the equipped state syncs through /api/save.
- No schema.sql migration is required for this update.
