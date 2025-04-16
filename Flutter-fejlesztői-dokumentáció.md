# GymGo Flutter App Wiki

Üdvözlünk a **GymGo Flutter alkalmazás** fejlesztői dokumentációjában!  
Ez a dokumentum áttekintést nyújt az app felépítéséről, funkcióiról, valamint a jövőbeli tervekről.

---

## Funkciók

### Webshop oldal
- Fitnesz termékek listázása.
- Termékek megtekintése részletes nézettel (kép, leírás, ár, értékelés).
- Keresési és szűrési lehetőségek.

### Termék részletező
- Kiválasztott termék részletes megjelenítése.
- „Kosárba helyezés” egyetlen kattintással.

### Kosár oldal
- Kosárba helyezett termékek megtekintése.
- Mennyiség növelése / csökkentése, termék eltávolítása.
- Teljes összeg automatikus számítása.

### Fizetés oldal
- Címek létrehozása / kiválasztása
- Fizetési lehetőség kiválasztása, bankkártya adatok megadása

### Bejelentkezés / Regisztráció oldal
- Felhasználót tudunk regisztrálni / bejelentkeztetni

### Profil oldal
- Felhasználói adatok megtekintése és szerkesztése.
- Gyors elérés a rendelési előzményekhez és beállításokhoz.

### Rendelések oldala
- Korábbi rendelések listázása rendelési azonosítóval, termékekkel, árakkal.

### Beállítások
- E-mail, jelszó és címek frissítése.

---

## App Felépítése

### `main.dart`
- Az alkalmazás belépési pontja.
- `MultiProvider` használata a `Provider` csomaggal.
- Téma és navigáció beállítása.

### Útvonalak

- `/` – Webshop oldal *(alapértelmezett)*  
- `/cart` – Kosár  
- `/profile` – Profil oldal  
- `/orders` – Rendelések  
- `/settings` – Beállítások  

### Állapotkezelés (State Management)

#### `CartProvider`
- Kosár állapotának kezelése: hozzáadás, törlés, mennyiség módosítás.
- Teljes ár kalkuláció.

#### `UserProvider`
- Felhasználói hitelesítés és adatok kezelése.
- Profilfrissítés.

---

## Felhasználói felület (UI)

### Téma
- Egységes sötét téma fekete háttérrel.
- Modern, letisztult gomb- és meződesign.

### Widgetek

- **AppBar** – egyedi `WebShopAppBar`, navigációs ikonokkal és keresővel.  
- **Cards** – termékek és rendelések megjelenítése lekerekített sarkokkal, árnyékkal.

### Reszponzív megjelenés

- `SingleChildScrollView` és `ListView` a gördíthető és reszponzív UI-ért.

---

### Jövőbeli fejlesztések (tervek)
- Fizetési integráció (Simple, PayPal)

- Push értesítések (rendelés frissítésekről)

- Kedvencek / Wishlist funkció
