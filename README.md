# Chirpy — TP Jour 3

Cours React JS, M2 MBDS, module 4 : **Chirpy branché au vrai backend**. Le fil, les créations, likes, suppressions, modifications et favoris sont enregistrés côté serveur et restent après un rechargement (F5).

- v1 : `usePosts` écrit à la main avec `useEffect`, `fetch` et `AbortController` (voir l'historique Git).
- v2 : **TanStack Query** (`useQuery`, `useMutation`, invalidation de `["posts"]`), like optimiste.
- Partie 4 : supprimer (E1), éditer (E2) et mettre en favori (E3) ses posts.

## Lancer

Il faut le backend **modifié** (routes `PATCH`, `DELETE` et favori ajoutées) : https://github.com/khamrichzineb6/chirpy-backend, cloné à côté de ce dossier.

```powershell
git clone https://github.com/khamrichzineb6/chirpy-backend.git
```

```powershell
# Terminal 1 : backend (http://localhost:3001)
cd chirpy-backend
npm install
$env:DELAY_MS=400; npm run dev

# Terminal 2 : un token de développement pour alice
curl.exe -s -X POST http://localhost:3001/auth/login -H "Content-Type: application/json" -d '{\"username\":\"alice\",\"password\":\"alice123\"}'
```

Créez `.env.local` (jamais commité) avec le token reçu :

```
VITE_API_URL=http://localhost:3001
VITE_DEV_TOKEN=eyJhbGciOi...
```

```powershell
# Terminal 3 : frontend (http://localhost:5173)
npm install
npm run dev
```

- Le backend repart du seed **à chaque redémarrage** et les identifiants changent : refaites le token, puis relancez `npm run dev`.
- Le backend n'accepte que l'origine `http://localhost:5173` (CORS). Sur un autre port, lancez-le avec `$env:CORS_ORIGIN="http://localhost:5175"`.

## Organisation

- `src/api/client.ts` : le seul `fetch` de l'application (URL, token, erreurs HTTP et réseau).
- `src/env.d.ts` : types de `import.meta.env`.
- `src/hooks/` : `usePosts`, `useMe`, `useCreatePost`, `useToggleLike` (optimiste), `useDeletePost`, `useUpdatePost`, `useToggleFavorite`.
- `src/components/` : `EditPostForm` (édition locale à la carte), `DeletePostButton` (erreur affichée sur la carte), et les composants des jours 1 et 2.
- `src/exercices/` : exercices des jours 1 et 2.
