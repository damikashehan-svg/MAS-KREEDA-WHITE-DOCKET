# MAS KREEDA SYNERGY — SAP TEAM | White Docket Management System

GitHub Pages මගින් Host කර, සියලුම දත්ත (Rack Files, Box Archive, Change Logs) **වෙනම Private GitHub Repository එකක** (`damikashehan-svg/MAS-KREEDA-WHITE-DOCKET-DB`, `data` branch → `white_docket_db.json`) ආරක්ෂිතව Save & Sync වන පද්ධතිය.

## Live URL & Repositories
- **Live Web App (GitHub Pages):** https://damikashehan-svg.github.io/MAS-KREEDA-WHITE-DOCKET/
- **Public App Repository:** https://github.com/damikashehan-svg/MAS-KREEDA-WHITE-DOCKET
- **Private Database Repository:** https://github.com/damikashehan-svg/MAS-KREEDA-WHITE-DOCKET-DB (`data` branch → `white_docket_db.json`)

## GitHub Cloud DB Sync සම්බන්ධ කිරීම (PC එකකට එක් වරක් පමණයි)
1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens** වෙත යන්න.
2. **Generate new token** ඔබා:
   - **Repository access:** `Only select repositories` → **`MAS-KREEDA-WHITE-DOCKET-DB`** පමණක් තෝරන්න.
   - **Repository permissions → Contents:** `Read and write` ලබා දෙන්න.
3. Generate කළ Token එක copy කරගන්න.
4. Live Web App එක විවෘත කර ඉහළ දකුණු කෙළවරේ ඇති **`GitHub DB: Offline`** බොත්තම ඔබන්න.
5. Username, Private DB Repo (`MAS-KREEDA-WHITE-DOCKET-DB`), Branch (`data`), File (`white_docket_db.json`) දැනටමත් පිරී ඇත — Token එක Paste කර **`Connect & Sync with GitHub`** ඔබන්න.
   - Token එක ඔබේ browser එකේ `localStorage` හි පමණක් ගබඩා වන අතර කිසිවිටෙක GitHub වෙත upload නොවේ.
