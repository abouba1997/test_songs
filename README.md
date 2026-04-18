# Fichiers média de test (seed / Render)

Ces fichiers sont la **source canonique** pour couvrir les constantes de seed (pochette, portrait, sample audio). Ils sont versionnés ici ; en **local**, le backend sert en priorité les mêmes ressources via `./data/...` (voir `donkili/data/cover/default.jpg`, etc.).

## Fichiers

| Fichier | Rôle |
|--------|------|
| `default_cover.jpg` | Pochette par défaut (équivalent `GET /api/v1/media/covers/default.jpg` en local) |
| `default_avatar.jpg` | Avatar utilisateur par défaut |
| `artist_portrait.png` | Portrait artiste (équivalent `artiste.png` en local) |
| `sample_song.flac` | Master de démo ; pointez `APP_MEDIA_REMOTE_SAMPLE_URL` vers l’URL **raw** GitHub de ce fichier sur Render si le disque n’a pas de `data/audio/`. |

## Après push sur GitHub

1. **URL raw** (exemple, branche `main`) :  
   `https://raw.githubusercontent.com/<org>/<repo>/main/test_songs/<fichier>`

2. **Render** (variables d’environnement) :  
   - `APP_SEED_CDN_BASE_URL=https://raw.githubusercontent.com/<org>/<repo>/main/test_songs`  
     → le `DataSeeder` enregistre en base des **URLs absolues** pour les pochettes / avatars (plus besoin de fichiers sur le disque éphémère).  
   - `APP_MEDIA_REMOTE_SAMPLE_URL=<même base>/sample_song.flac`  
     → repli stream quand les clés `sample_song.*` n’ont pas de fichier local.

3. Optionnel : surcharger uniquement un nom de fichier avec  
   `APP_SEED_CDN_DEFAULT_COVER`, `APP_SEED_CDN_DEFAULT_AVATAR`, `APP_SEED_CDN_ARTIST_PORTRAIT`.

## Dev local

Ne définissez pas `APP_SEED_CDN_BASE_URL` : les URLs restent relatives (`/api/v1/media/...`) et les fichiers sous `donkili/data/` sont utilisés.
