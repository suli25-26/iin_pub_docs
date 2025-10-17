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
| /updatedrink | UPDATA | nem | update | Ital frissítése |
| /deletedrink | DELETE | nem | delete | Ital törlése |

| Végpont | Metódus | Auth | CRUD | Leírás |
|-|-|-|-|-|
| /packages | GET | nem | read | Csomagolások lekérdezése |
| /create | POST | nem | create | Csomagolás létrehozása |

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
* type_id
* package_id
