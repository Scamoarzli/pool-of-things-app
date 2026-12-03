# pool-of-things-app – Hinweise für Claude

- Spezifikation: `../pool-of-things-spec` (Quelle der Wahrheit). Features mit `/pot:implement <feature>` umsetzen.
- Die App spricht ausschließlich über die API des Backends (`../pool-of-things-backend`).
  Den API-Vertrag aus `contracts/` des jeweiligen Features verwenden.
- Rollen (z. B. Mechaniker:in, Stationsbetreuung, Admin) gelten pro Tenant; die UI zeigt nur,
  was die Rolle im aktuellen Tenant darf.
- Noch kein Code: Technologie (z. B. React Native/Expo, Flutter, PWA) wird in der Spec entschieden.
