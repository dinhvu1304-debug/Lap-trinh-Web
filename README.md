# Lap-trinh-web - Helpdesk Project ERP Core
Repository dự án môn Lập trình Web của nhóm. Dự án được phát triển dựa trên mã nguồn ERP Core do giảng viên cung cấp.

**Tr╞░ß╗¢c khi ph├ít triß╗ân:** ─æß╗ìc [H╞░ß╗¢ng dß║½n kß╗╣ thuß║¡t custom ERP.Core](CUSTOMIZATION_GUIDE.md). Th├ánh vi├¬n l├ám tr├¬n fork; chß╗ë Leader ─æ╞░ß╗úc ghi v├á t├¡ch hß╗úp v├áo repo gß╗æc.

Bß╗Ö y├¬u cß║ºu nghiß╗çp vß╗Ñ cho 24 ph├ón hß╗ç, gß╗ôm 168 main flow (120 nghiß╗çp vß╗Ñ + 48 AI tß╗▒ build model): [mß╗Ñc lß╗Ñc y├¬u cß║ºu ERP](REQUIREMENTS.md). Mß╗ùi ph├ón hß╗ç l╞░u mß╗Öt file REQUIREMENTS.md ri├¬ng trong Modules.

**Bß║»t buß╗Öc khi l├ám ph├ón hß╗ç:** [chuß║⌐n AI tß╗▒ build model](AI_REQUIREMENTS_STANDARD.md), [dß║½n chß╗⌐ng phß║ºn mß╗üm](REFERENCE_SOURCES.md), [hiß╗çn trß║íng triß╗ân khai](IMPLEMENTATION_AUDIT.md). Mß╗ùi ph├ón hß╗ç c├│ 7 luß╗ông, 2 task AI vß╗¢i huß║Ñn luyß╗çn/─æ├ính gi├í ri├¬ng.

**─É├ú c├│ [T├¡nh n─âng mß║½u 24 module](STUDENT_EXAMPLES.md):** tß║ío/sß╗¡a bß║ún nh├íp c├│ revision, kiß╗âm tra nghiß╗çp vß╗Ñ qua queue `examples`, kß║┐t quß║ú v├á audit. Mß╗ùi `Modules/<Code>/Examples/` c├│ workflow vß╗¢i comment, README, fixtures v├á hß╗úp ─æß╗ông hai task AI ch╞░a huß║Ñn luyß╗çn.

─É├ú c├│ [48 t├ái khoß║ún sinh vi├¬n v├á dß╗» liß╗çu chß║íy thß╗¡](STUDENT_ACCOUNTS.md), ph├ón quyß╗ün theo module. Nh├│m custom Odoo ─æß╗ìc [bß╗Ö t├ái liß╗çu Odoo ri├¬ng](Odoo/README.md).

Module AI ─æ├ú c├│ quß║ún l├╜ t├ái liß╗çu, phi├¬n bß║ún, quyß╗ün ─æß╗ìc, ─æß╗ô thß╗ï tri thß╗⌐c v├á hß╗Åi ─æ├íp Qwen 2.5 c├│ tr├¡ch dß║½n. Xem [h╞░ß╗¢ng dß║½n Module AI](Modules/AI/README.md) ─æß╗â sß╗¡ dß╗Ñng, vß║¡n h├ánh v├á kiß╗âm tra.

Laravel 13 modular ERP starter. The first implementation includes a searchable app launcher, 24 discoverable module skeletons, a Super Admin module configuration page, database-backed module settings, multi-driver database configuration, and Docker Compose services. The local Compose setup serves Laravel directly so it does not need separate Nginx or Redis images from Docker Hub.

## Start locally with Docker

1. Copy `.env.example` to `.env`.
2. Start the MySQL profile: `docker compose --profile mysql up -d --build` (or `docker compose --profile mysql up -d` after the app image has been built).
3. Generate an app key: `docker compose --profile mysql exec app php artisan key:generate`.
4. Reload the key from `env_file`: `docker compose --profile mysql up -d --no-build --force-recreate app worker`, then `docker compose --profile mysql exec app php artisan config:clear`.
5. Create the schema and initial module settings: `docker compose --profile mysql exec app php artisan migrate --seed`.
6. Create the first Super Admin: `docker compose --profile mysql exec app php artisan erp:make-super-admin admin@example.com`.
7. Open `http://localhost:8080`.

Select another database profile and change `DB_CONNECTION`, host and port in `.env` before starting it: `pgsql` with `--profile pgsql`, or `sqlsrv` with `--profile sqlsrv`. SQL Server uses the PHP `pdo_sqlsrv` and `sqlsrv` extensions in the app image.

The 23 modules outside AI now open commented training examples with drafts, version checks, isolated validation jobs and audit. Full business workflows and student-trained AI tasks remain implementation requirements. Module-specific migrations and seeders belong under each module's `Database/` directory.

## Module metadata

Each `Modules/<Name>/Config/config.php` declares the default label, icon, color, enabled state, order, group and route. `modules:list` prints the discovered modules. The Super Admin page stores runtime overrides in `system_modules`; module routes check the stored enabled state on every request.
