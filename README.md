# *WEEK 4 : METADATA*

**Tools learned:**
1. `file`
2. `strings`
3. `exiftool`
4. `hexeditor`
5. `binwalk`

## Task

| Picture        | Tools             | Link / Command       | POC  | Analysis |
|----------------|-------------------|----------------------|------|----------|
| Ocean.jpg      | exiftool          | https://exif.tools/  | <img width="1137" height="493" alt="Screenshot 2026-04-17 213311" src="https://github.com/user-attachments/assets/f2e3d069-59b0-4fa4-841d-33a7968c45f9" /> | Online tools but didn't get same result like in Kali          |
|                |                   | `exiftool ocean.jpg` | <img width="1137" height="493" alt="Screenshot 2026-04-17 213311" src="https://github.com/user-attachments/assets/81482da1-9641-47e9-a97a-ef491537fbbe" /> | Can clearly saw the flag in comment section          |
| Computer.jpg   | Hexeditor         | https://hexed.it/    | <img width="1349" height="309" alt="Screenshot 2026-04-17 220948" src="https://github.com/user-attachments/assets/46edeb79-3ef7-4a98-aa28-37a4b5037b97" /> | Analyse the docs header      |
|                |                   | `hexeditor computer.jpg` | <img width="1113" height="403" alt="Screenshot 2026-04-17 221117" src="https://github.com/user-attachments/assets/f75a1d64-d13e-4d07-a227-e7133b7f0462" />   | Hexeditor in kali is really easy to use. |
| dog.jpg        | binwalk           | `binwalk dog.jpg` <br> `binwalk -e dog.jpg` <br> `cd _dog.jpg.extracted/` | <img width="1097" height="524" alt="Screenshot 2026-04-17 222812" src="https://github.com/user-attachments/assets/894433b4-b5de-465c-bf30-19c30671b228" /> | `binwalk` usually use for finding hidden file in the main file  |
| computer.jpg   | strings           | https://www.dcode.fr/strings-extractor | <img width="709" height="318" alt="Screenshot 2026-04-17 223148" src="https://github.com/user-attachments/assets/90a084c5-20f5-4c1e-9571-addadb1268d5" /> | online tools for command `strings` |
|                |                   | `strings computer.jpg`| <img width="421" height="319" alt="Screenshot 2026-04-17 223246" src="https://github.com/user-attachments/assets/e6cd7c2b-58bd-476b-8ab8-410482a98b6b" /> | used to extract human-readable text from files, especially binary files.          |
| solitaire.exe  | file | `file solitaire.exe` | <img width="613" height="134" alt="Screenshot 2026-04-17 223953" src="https://github.com/user-attachments/assets/396bddda-d70b-4d00-9d79-0cb181ee7741" /> | solitare.exe is actually a PNG file |
| rubiks.jpg     | file | `file rubiks.jpg`    | <img width="601" height="79" alt="Screenshot 2026-04-17 224025" src="https://github.com/user-attachments/assets/a7afe2aa-f84e-43c6-9403-8782c1091fb7" /> | After checking the jpg file is actually a png |


