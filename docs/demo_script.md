# NENBOT Demo Script

## 1. Start the System

```powershell
python backend/app/rag/ingest.py
uvicorn backend.app.main:app --reload
```

Open `frontend/index.html`.

## 2. Hunter x Hunter Question

Ask:

```text
Who is Killua Zoldyck?
```

Expected result: NENBOT explains Killua using Hunter x Hunter context and shows public-safe metadata chips.

## 3. Memory Follow-Up

Ask:

```text
What is his Nen ability?
```

Expected result: NENBOT uses the previous question to understand that "his" refers to Killua.

## 4. Simple Explanation

Ask:

```text
Explain Nen simply
```

Expected result: NENBOT gives a beginner-friendly explanation of aura, Ten, Zetsu, Ren, Hatsu, and categories.

## 5. List Question

Ask:

```text
List all Nen types
```

Expected result: NENBOT returns a concise numbered or bulleted list.

## 6. Comparison Question

Ask:

```text
Compare Gon and Killua
```

Expected result: NENBOT compares personality, background, Nen affinity, and story role.

## 7. Team Information

Ask:

```text
Who are your team members?
```

Then ask:

```text
Who is Fodhil?
```

Then ask:

```text
How old is he?
```

Expected result: NENBOT answers from `backend/data/team/team.json` and resolves `he` to Fodhil.

## 8. Out-of-Scope Refusal

Ask:

```text
What is the capital of France?
```

Expected result: NENBOT politely refuses and says it is specialized only in Hunter x Hunter and project team information.

## 9. Streaming Check

Expected result during each generated answer: the assistant bubble appears immediately, text streams progressively, and metadata chips appear at the end.
