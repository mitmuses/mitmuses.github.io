# Moving members to alumni

**These commands edit the live database, even from localhost.** Run each one **once**, then wait 5 seconds and refresh before the next. Running two on the same page load creates duplicates.

## 1. Back up

In the [Firebase Console](https://console.firebase.google.com), open `mitmuses-8c97c-restore` → **Realtime Database** → ⋮ menu → **Export JSON**.

Return to **Realtime Database** tab → **Rules** and then update  ".write" to be set to `true`. Make sure to set it back to false after finishing (for security reasons).

## 2. Open the console

1. Go to the site's **members** page and wait for both the members and alumni lists to appear.
2. Open DevTools (Cmd+Option+J in Chrome on Mac, Ctrl+Shift+J on Windows).

## 3. Move people

Pick **one**.

**By name:**

```js
angular.element('#members').scope().migrateAlumniByNames(['First Last', 'First Last'])
```

Names must match the database exactly, including spaces. To list them:

```js
angular.element('#members').scope().members.map(m => m.name)
```

**By class year** (moves everyone with that year **or earlier**):

```js
angular.element('#members').scope().migrateAlumniByYear(2026)
```

## 4. Sort

Wait 5 seconds, refresh, let the lists load, then run:

```js
angular.element('#members').scope().sortAlumni()
```

## 5. Check

Wait 5 seconds and refresh. Everyone you moved should appear once under Alumni and no longer under members.

## Adding a new member

1. Add their headshot to `img/headshots/` and push it. The `photo` path must match the filename exactly, including capitals.
2. Do steps 1 and 2 above (back up, set ".write" to `true`, open the console).
3. Run this once per person, with their details:

```js
angular.element('#members').scope().members.$add({
  name: 'Jane Doe',
  year: 2030,
  major: 'Computer Science',
  photo: '/img/headshots/jane.jpg',
  positions: ['Treasurer', 'Social Chair'],
  other_activities: ['Dance', 'Tennis']
}).then(() => console.log('added'), console.error)
```

Leave out `positions` or `other_activities` if they have none. It prints `added` once saved.

4. To sort members by year and name, refresh, let the lists load, then run:

```js
angular.element('#members').scope().sortMembers()
```

5. Set ".write" back to `false`.

## Fixing problems

| Problem | Fix |
|---|---|
| Moved someone by mistake | Run `angular.element('#members').scope().migrateMembersByNames(['First Last'])`, wait, refresh, then run `angular.element('#members').scope().sortMembers()` |
| Duplicate alumni | Refresh, then run `angular.element('#members').scope().deduplicateAlumni()` |
| Anything REALLY BAD | In the Firebase Console, select the top-level node and use **Import JSON** with your backup. This replaces the whole database |

Moral of the story: back things up before you do anything...
