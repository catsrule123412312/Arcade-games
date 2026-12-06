# Leaderboard score security

Scores produced in a browser are user-controlled. A player can edit game state,
call `postMessage` themselves, or send a REST request without using the page.
Client-side checks and a public Supabase anon key cannot prove that a score was
earned honestly.

The leaderboard SQL now follows a fail-closed setup:

- Public visitors can read only rows marked `verified`, including TUFFBORN rows.
- `anon` and `authenticated` cannot insert, update, or delete leaderboard rows.
- Existing rows are kept but marked unverified, so they no longer appear in
  ranked results until checked.
- Flipline endless mode sends its deterministic replay to the
  `verify-flipline-score` Edge Function. The function reruns the simulation and
  inserts the server-calculated result only when it matches.
- The other games currently send only client-calculated scores (or save-derived
  records); none supplies a compact proof that a server can independently
  reproduce. Those scores stay local and are not submitted. TUFFBORN's former
  casual submission endpoint now returns `410 Gone`.
- A trusted Edge Function uses the Supabase `service_role` to insert verified
  rows. Never put that key in a browser page.

Flipline is currently the only game with a compact server-verifiable proof. Its
verifier checks the seed, difficulty, action ordering,
game-over state, and replayed banked score. Editing the displayed score will
not raise the score accepted by the server. A valid high-scoring input replay
can be submitted only once; the database stores a unique hash of each replay.
This does not stop bots from playing the game, and the verifier does not yet
support daily mode or the other games. Adding another game requires a
game-specific replay or equivalent proof; accepting a client-reported number
or imposing bounds alone is not server-side verification.

Run the updated `supabase-leaderboard.sql` in the Supabase SQL Editor. With the
Supabase CLI installed, run `supabase start`, then
`supabase functions serve verify-flipline-score` to test the Edge Runtime
locally. Deploy it with `supabase functions deploy verify-flipline-score`.
After running the SQL update, deploy `submit-tuffborn-record` as well if that
function was previously deployed, so the old endpoint stops accepting casual
records.
Supabase injects the project URL and secret API key into the function runtime;
the function never sends that secret to the browser. The browser uses the
existing public key to call the function. Local game saves continue working if
the function is not deployed.

The browser game and Edge Function now use the same simulation module at
`supabase/functions/_shared/flipline-sim.js`, so their scoring rules cannot
drift independently.
