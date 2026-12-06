# QUIZ MASTER ROOMS

Quiz multijoueur en temps réel (React-free, un seul fichier `index.html`) propulsé par **Supabase** (base, Realtime, RPC, auth anonyme).

## Fichiers

| Fichier | Rôle |
|---|---|
| `001_quiz_master_rooms_schema.sql` | Tables, index, contraintes, RLS, Realtime |
| `002_rpc_and_demo.sql` | Fonctions serveur (RPC) + quiz de démo |
| `index.html` | Application complète (frontend) |

## Installation Supabase

1. **SQL Editor → New query** : coller **tout** `001_quiz_master_rooms_schema.sql` → **Run**.
2. **New query** (onglet vide) : coller **tout** `002_rpc_and_demo.sql` → **Run**.
   - Premier script : `-- QUIZ MASTER ROOMS — Migration 001`, dernier : `alter publication ... room_results;`
   - Deuxième script : commence par `Migration 002`, finit par `end $$;`
3. Recharger le cache API :
   ```sql
   notify pgrst, 'reload schema';
   ```
4. Vérifier :
   ```sql
   select proname from pg_proc where proname in ('create_room','join_room','start_game');
   ```
   Doit retourner 3 lignes.
5. **Authentication → Sign In / Providers** : activer **Allow anonymous sign-ins** → Save.

## Configuration

L'URL du projet et la clé **publishable** sont dans `index.html` (début du `<script>`) :

```js
const sb = supabase.createClient('https://VOTRE-PROJET.supabase.co', 'sb_publishable_...');
```

Ne jamais mettre la clé `secret` / `service_role` dans le frontend.

## Tester en local

Ouvrir `index.html` dans le navigateur, ou lancer un serveur :

```bash
npx serve .
```

Test multijoueur : un onglet normal (hôte) + un onglet de navigation privée (joueur).

1. Hôte : **Créer une salle** → quiz « Démo : Culture générale ».
2. Joueur : **Rejoindre** avec le code à 6 caractères.
3. Hôte : **Lancer le quiz**.

## Déploiement (Vercel)

1. Placer `index.html` dans un dossier.
2. vercel.com → **Add New → Project** (ou `npx vercel` dans le dossier). Framework : **Other**.
3. Dans Supabase → **Authentication → URL Configuration** : mettre l'URL Vercel dans **Site URL**.

## Sécurité

- Les clients ne font que **lire** (RLS). Scores, réponses, statut et classement sont écrits uniquement par des fonctions `SECURITY DEFINER`.
- `quiz_questions.correct_answer` n'est pas lisible côté client ; `get_correct` ne la renvoie qu'une fois la question fermée.
- Validité des réponses jugée avec l'horloge du serveur ; une seule réponse par joueur et par question (contrainte unique).

## Dépannage

| Erreur | Solution |
|---|---|
| `Could not find the function public.create_room` | `002` non exécuté (ou collé incomplet) → relancer, puis `notify pgrst, 'reload schema';` |
| `Anonymous sign-ins` | Activer les connexions anonymes (étape 5) |
| `Salle introuvable` | Vérifier le code (6 caractères, sans O/0/I/1) |
| Rien ne se met à jour en direct | Vérifier que les tables sont dans la publication `supabase_realtime` |

## Intégration future dans QUIZ MASTER BTS ATLAS

Colonnes prévues : `external_app`, `external_ref` (salles), `external_user_id`, `external_student_id` (joueurs), `external_owner_id` (quiz). Le module n'écrit dans aucune table de la plateforme parente.

Ouverture depuis la plateforme parente :

```html
<a href="https://VOTRE-ROOMS.vercel.app/?code=ABC123">Rejoindre la salle</a>
```

(ou intégration par `<iframe src="https://VOTRE-ROOMS.vercel.app/">`).

## Limites de cette version

Mode équipe, mélange des réponses, animation des changements de rang, durée totale du quiz : non inclus.
