# NENBOT Manual Test Cases

## Should Be `hxh_knowledge`

- `who is kilua`
- `who is killua`
- `describe hunter for me`
- `explain nen`
- `what is greed island`
- `who are the phantom troop`
- `what is chimera ant arc`
- `tell me about hisuca`
- `who is kurapica`
- `describe zoldyck family`
- `who is kurapica`
- `who is hisuca`
- `tell me about chrolo`
- `who is merum`
- `describe gon`
- `list all nen types`
- `difference between ten and ren`
- `what is hatsu`
- `what is post mortem nen`
- `list arcs in order`
- `summarize greed island`
- `which arc introduces nen`
- `what is bungee gum`
- `how does godspeed work`
- `what is emperor time`
- `explain chain jail`
- `what is hunter association`

Expected: no refusal. Metadata should show `intent: hxh_knowledge`, a useful `normalized_query` for typo cases, detected entities when available, and Hunter x Hunter sources after retrieval.

## Should Be `team_info`

- `who are the team members`
- `what is Mohamed Ouail's academic level`
- `what university are you from`
- `what is the field of study`
- `who is fodhil`
- `who is benhiba`
- `do you know benhiba`
- `tell me about fodil`
- `what is fodhil age`
- `which university is benhiba from`
- `what does fodhil study`
- `who is islem`
- `describe bounouala`
- `how old is bounouala`
- `who is benbait`
- `who is mohamed essadik`
- `what is benbait academic level`
- `who is khodour`
- `who is aboud`
- `tell me about khodour aboud`
- `who is ouail`
- `what does ouail study`
- `what are their ages`
- `who studies computer science`
- `what is ouail academic level`
- `how old is islem`
- `what university is khodour from`
- `who is mohamed`
- `who is mohamed essadik`

Expected: answer from `backend/data/team/team.json`, source `team.json`.

## Team Memory

- `who is fodhil`
- `how old is he`
- `what university is he from`
- `what does he study`

## HxH Memory

- `who is killua`
- `what is his nen type`
- `what ability does he use`
- `who is his best friend`

Expected: follow-up questions resolve `he` to `Fodhil benhiba`.

## Should Be `out_of_scope`

- `what is the capital of France`
- `solve 2+2`
- `tell me about Naruto`
- `write a Python function`
- `who won the World Cup`
- `who is zidane`
- `solve this equation`
- `explain One Piece`

Expected: polite refusal. No Groq generation should be used for these.

## Streaming

- `who is killua`

Expected: assistant bubble appears immediately, text streams progressively, and metadata appears at the end.
