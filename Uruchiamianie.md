W celu uruchomiena jest konieczne sklonowanie Repo a nastepnie

##### To run mobile app:

1. open _mobile/Szybkonauk_ directory in Android Studio
2. wait until everything loads
3. click build/run button

##### To run backend app:

1. Navigate to _backend/szybkonauk_
2. create .env based on .env.example
3. Start database from docker compose
4. `npm ci`
5. `npx prisma migrate dev`
6. `npm start`

Make sure backend url in mobile app is correct