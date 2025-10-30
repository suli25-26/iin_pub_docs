# Pub backend felhasználói dokumentáció

```bash
cd api
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
```

## Végpontok

| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /drinks | GET | nem | read | Italok lekérése |
| /drink | GET | nem | read | Egy ital lekérése |
| /newdrink | POST | nem | create | Új ital felvétele |
| /updatedrink/{id} | UPDATE | nem | update | Ital frissítése |
| /deletedrink/{id} | DELETE | nem | delete | Ital törlése |


| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /types | GET | nem | read | Típusok lekérdezése |
| /newtype | POST | nem | create | Új típus felvéte |
| /updatetype/{id} | PUT | nem | create | Típus módosítása |
| /deletetype/{id} | DELETE | nem | típus törlése |


| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /packages | GET | nem | read | Csomagok lekérdezése |
| /newpackage | POST | nem | create | Új csomag felvéte |
| /updatepackage/{id} | PUT | nem | create | Csomag módosítása |
| /deletepackage/{id} | DELETE | nem | Csomag törlése |


## Italok kezelése

### Italok lekérdezése

GET /api/drinks

### Egy ital lekérése

GET /api/drink

Nincs megvalósítva

### Ital felvétele

POST /api/newdrink

A következő mezőket kell megadni:

* drink
* amount
* price
* type - létező típusnév megadása kötelező
* package - létező csomagnév megadása kötelező

## Típusok kezelése

## Csomagok kezelése