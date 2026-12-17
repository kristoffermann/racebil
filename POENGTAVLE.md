# Slå på den felles poengtavlen (gratis)

Uten dette ser hver spiller bare sine egne resultater. Med en gratis Supabase-database ser alle den samme tavlen.

1. Lag en gratis konto på https://supabase.com og trykk **New project**. Velg et navn og et passord til databasen, og velg en region i Europa.
2. Gå til **SQL Editor** i menyen til venstre, lim inn dette og trykk **Run**:

```sql
create table scores (
  id text primary key,
  n text, p int default 0, d int default 0, w int default 0,
  b0 real, b1 real, b2 real, b3 real, b4 real, b5 real,
  updated_at timestamptz default now()
);
alter table scores enable row level security;
create policy "alle kan lese" on scores for select using (true);
create policy "alle kan legge til" on scores for insert with check (true);
create policy "alle kan oppdatere" on scores for update using (true);
```

3. Gå til **Project Settings** og så **API**. Der finner du **Project URL** og nøkkelen merket **anon public**. Den nøkkelen er laget for å ligge åpent i nettsider. Bruk aldri nøkkelen som heter **service_role**.
4. Åpne `index.html` her på GitHub, trykk blyanten for å redigere, og finn linjen

```js
const LB_CONFIG={url:'',key:''};
```

   Lim inn adressen mellom de første fnuttene og nøkkelen mellom de andre. Trykk **Commit changes**.

Etter et par minutter deler alle spillerne samme poengtavle. Siden alle kan skrive til tavlen, er det mulig å jukse for den som kan litt programmering. Det er vanlig for små hobbyspill.
