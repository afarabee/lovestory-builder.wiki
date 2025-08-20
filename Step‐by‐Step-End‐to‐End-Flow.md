
## Step-by-Step Flow

### 1. App Initialization

* User opens app or clicks `+ New User Story`
* UI displays only `Raw Input` section (Role, Action, Goal, Feature Name/Description)
* **Component**: React UI + global state reset

---

### 2. User Completes Raw Input Form

* User enters: Role, Goal, Benefit, Feature
* Form validation confirms readiness
* Input passed to backend service
* **Component**: `PromptTemplate`
* Prompt Ref: `generate_user_story` (Step 3)

---

### 2.5. Inject Project Settings into Prompt Context

* System gathers project metadata, personas, AI preferences, and (future) file library references
* Context block assembled to guide LLM output

---

### 3. AI/LLM Generates User Story


```python
def generate_user_story(raw_input: str, context: dict):
    """
    Turn raw input into a structured user story using project context.
    """

    prompt = f"""You are an expert Agile product owner helping generate a user story.

Context:
Project: {context.get('project_name')}
Description: {context.get('project_description')}
Persona: {context.get('persona')}
Tone: {context.get('tone')}
Format: {context.get('format')}

Task:
Turn the following raw input into a structured user story following INVEST:
'{raw_input}'

Return as JSON:
{{
  "title": "...",
  "description": "...",
  "acceptance_criteria": ["...", "..."],
  "definition_of_done": ["...", "..."],
  "story_points": 5,
  "tags": ["backend", "compliance"]
}}
"""

    response = openai.ChatCompletion.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message['content']
```

---

### 3A. Construct Story Prompt (Optional Utility)

This remains as a helper if you want to pass structured fields instead of raw input:

```python
def construct_story_prompt(inputs, context):
    return f"""
You are a senior CRL Product Owner.

Write a user story based on:
- Role: {inputs['role']}
- Goal: {inputs['goal']}
- Benefit: {inputs['benefit']}
- Feature: {inputs['featureName']}

Project context:
{context}

Output:
1. Title
2. User Story ("As a...")
3. Acceptance Criteria (Given/When/Then format)
4. Definition of Done
5. Tags
6. Estimated story points (1–13)
    """.strip()
```

This helper feeds into `generate_user_story` if you prefer a structured pipeline.

---

### 4. Call OpenAI Wrapper

```python
def call_openai(prompt, model="gpt-4o", temperature=0.4):
    response = openai.ChatCompletion.create(
        model=model,
        messages=[
            {"role": "system", "content": "You are a Product Owner assistant."},
            {"role": "user", "content": prompt}
        ],
        temperature=temperature
    )
    return response['choices'][0]['message']['content']
```

---

## 5. UI Updates with Generated Content

* Populate Story Details panel
* Display:

  * Title, Description, AC
  * Dev Notes section
  * Push to ADO section
  * Chat panel (expanded)
  * Session Data Viewer (if toggled)
* **Component**: React UI only

---

## 6. Chat Panel for Refinement

* User types refinement suggestions like:

  * “Make it more concise”
  * “Add another AC”
* Routed to Context/Prompt Builder → Backend → Re-generation
* **Component**: `ConversationalChain`

### Refinement Functions

```python
def refine_story_prompt(existing_story, user_instruction):
    return f"""
Here is an existing user story:

{existing_story}

Instruction: {user_instruction}

Refactor the story accordingly. Keep the original structure unless otherwise stated.
"""

def refine_field(field_name, current_value, user_instruction):
    prompt = f"""You are refining the {field_name} of a user story.

Current {field_name}: {current_value}
User Request: {user_instruction}

Return only the improved {field_name}.
"""
    response = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message['content']
```


### Refinement (JSON-based)

#### Refine Entire Story (JSON-based)

```python
def refine_story(existing_story: dict, user_instruction: str):
    prompt = f"""You are refining a user story.

Here is the current story (JSON):
{json.dumps(existing_story, indent=2)}

Instruction: {user_instruction}

Return the updated story in the same JSON format.
"""
    response = openai.ChatCompletion.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.choices[0].message['content'])
```

#### Refine a Single Field (JSON-based)

```python
def refine_field(field_name: str, current_value: str, user_instruction: str):
    prompt = f"""You are refining a field of a user story.

Field: {field_name}
Current Value: {current_value}
User Request: {user_instruction}

Return as JSON:
{{"{field_name}": "improved value"}}
"""
    response = openai.ChatCompletion.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.choices[0].message['content'])
```



---

# Step 7: Backend rebuilds prompts

### Goal

Turn a user refinement request into a fresh prompt that includes the latest story JSON and any retrieved context, then call the LLM.

### Inputs

* `story`: the current story JSON in session
* `user_instruction`: plain text like “make AC bullet points more specific”
* `context`: project settings + optional retrieved snippets
* Optional: `scope` = `"full"` or `"field"`, and `field_name` if `"field"`

### Algorithm

1. **Load latest story JSON** from session or DB.
2. **If scope = field**, extract `current_value = story[field_name]`.
3. **Optionally refresh context**

   * If your RAG toggle is on, re-run retrieval with the instruction as query terms.
   * Merge retrieved passages into `context["retrieval_snippets"]`.
4. **Build prompt**

   * For full story:

     * Use `refine_story(story, user_instruction)` prompt template.
   * For field:

     * Use `refine_field(field_name, current_value, user_instruction)` template.
5. **Call LLM** with JSON-required output.
6. **Validate** response against schema.
7. **Return a “suggestion” object** that the UI can display and apply.

### Suggestion object (returned to UI)

```json
{
  "id": "sugg_01f3e2",
  "scope": "full",
  "field_name": null,
  "before": { "title": "...", "description": "...", "acceptance_criteria": ["..."] },
  "after":  { "title": "...", "description": "...", "acceptance_criteria": ["..."] },
  "diff": [
    { "path": "/acceptance_criteria/1", "op": "replace", "before": "old", "after": "new" }
  ],
  "metadata": {
    "created_at": "2025-08-19T18:22:05Z",
    "model": "gpt-4o",
    "temperature": 0.4,
    "prompt_chars": 1342,
    "retrieval_used": true
  }
}
```

### Backend endpoint

```
POST /api/refine
Body:
{
  "story": { ... },
  "user_instruction": "Add a negative AC",
  "context": { ... },
  "scope": "full" | "field",
  "field_name": "description" | null
}

Response: { "suggestion": { ... } }
```

### Pseudocode

```python
def post_refine(payload):
    story = payload["story"]
    user_instruction = payload["user_instruction"]
    context = maybe_refresh_context(payload["context"], user_instruction)

    if payload.get("scope") == "field":
        out_json = refine_field_json(
            field_name=payload["field_name"],
            current_value=story[payload["field_name"]],
            user_instruction=user_instruction,
            context=context
        )
        after = { **story, payload["field_name"]: out_json[payload["field_name"]] }
    else:
        after = refine_story_json(story, user_instruction, context)

    suggestion = build_suggestion(story, after, meta=context["meta"])
    return {"suggestion": suggestion}
```

---

# Step 8: Suggestions displayed (apply / undo)

### Goal

Show the suggestion and allow the user to apply it or discard it.

### UI behavior

* Render a **diff viewer** using `suggestion.diff`.
* Show buttons:

  * **Apply Suggestion**
  * **Discard**
* Optional “Show JSON” expanders for `before` and `after`.

### Client state shape

```ts
type SessionState = {
  story: StoryJSON
  suggestions: Suggestion[]     // last N suggestions
  undoStack: StoryJSON[]        // for immediate undo
  versionHistory: VersionEntry[]
  flags: { isApplying: boolean }
}
```

### Accessibility and UX notes

* Put keyboard focus on the **Apply** button.
* Provide a single-key shortcut like `a` for apply and `u` for undo.

---

# Step 8a: Apply suggestion (session data updated)

### Goal

Move the change into live session state with an **optimistic update** and enable one-click Undo.

### Algorithm

1. Push the **current story** onto `undoStack`.
2. Replace `session.story = suggestion.after`.
3. Render updated fields in the UI.
4. Optionally send a **non-blocking** call to persist the change to the server.
5. Keep the `suggestion` in the list with status `applied`.

### Optimistic apply + Undo

* **Optimistic Apply**: update state immediately, show a small toast “Applied. Undo?”
* **Undo**: pop from `undoStack` and restore story

### Backend endpoint (optional persistence)

```
API (optional)

POST /api/session/apply
Body: { "suggestion_id": "sugg_01f3e2", "story_after": { ... } }
Response: { "ok": true }
```

### Client-side pseudocode

```ts
function applySuggestion(sugg: Suggestion) {
  state.undoStack.push(deepClone(state.story))
  state.story = deepClone(sugg.after)
  state.suggestions = [sugg, ...state.suggestions]
  toast("Applied. Press U to undo.")
}

function undoLast() {
  const prev = state.undoStack.pop()
  if (!prev) return
  state.story = prev
  toast("Reverted.")
}
```

### Edge cases

* If schema validation fails on `after`, **do not apply**. Show error: “Suggestion failed validation.”
* If persistence fails, keep the optimistic update but show a warning badge: “Not yet saved.”

---

# Step 9: Version snapshot saved automatically

### Goal

Create a timestamped, immutable record of the story after the change. This supports audit trails, comparison, and “restore to version.”

### When to snapshot

* After a successful **Apply Suggestion**
* After manual edits (if you allow them)
* On “Push to ADO” as a special labeled snapshot

### Version model

```json
{
  "id": "ver_20250819_182210_001",
  "created_at": "2025-08-19T18:22:10Z",
  "story": { ... }, 
  "label": "post-apply", 
  "source": "suggestion:sugg_01f3e2",
  "author": "aimee",
  "hash": "sha256:9c0a..."
}
```

### Diff storage (optional but useful)

Store a compact JSON Patch along with the full story to save space.

```json
{
  "patch": [
    { "op": "replace", "path": "/tags/0", "value": "security" }
  ]
}
```

### Backend endpoint

```
POST /api/version/snapshot
Body:
{
  "story": { ... },
  "label": "post-apply",
  "source": "suggestion:sugg_01f3e2"
}

Response:
{ "version": { ... } }
```

### Client flow

1. After `applySuggestion`, call `/api/version/snapshot`.
2. Append returned `version` to `state.versionHistory`.
3. Show toast: “Snapshot saved.”

### Restore flow

```
POST /api/version/restore
Body: { "version_id": "ver_..." }

Response: { "story": { ... } }
```

Client replaces `state.story` and creates another snapshot labeled `"restore"`.

---

## Glue code: validation, diffing, and schema

### JSON Schema (example)

```json
{
  "type": "object",
  "required": ["title","description","acceptance_criteria","definition_of_done","story_points","tags"],
  "properties": {
    "title": { "type": "string", "minLength": 3 },
    "description": { "type": "string", "minLength": 10 },
    "acceptance_criteria": { "type": "array", "items": { "type": "string" }, "minItems": 1 },
    "definition_of_done": { "type": "array", "items": { "type": "string" }, "minItems": 1 },
    "story_points": { "type": "integer", "minimum": 1, "maximum": 13 },
    "tags": { "type": "array", "items": { "type": "string" } }
  },
  "additionalProperties": false
}
```

### Validation hook

* Run schema validation on `suggestion.after`.
* Reject if invalid. Return friendly messages to UI.

### Diff generation

* Use a JSON Patch library to compute `diff` between `before` and `after`.
* Store inside `suggestion.diff` and in `version.patch`.

---

## Minimal end-to-end sequence

```mermaid
sequenceDiagram
  actor User
  participant UI
  participant API
  participant LLM
  participant Store as Session/DB

  User->>UI: Enter refinement instruction
  UI->>API: POST /api/refine {story, instruction, context}
  API->>LLM: Prompt (story + instruction + context)
  LLM-->>API: JSON suggestion result
  API->>API: Validate + build suggestion (with diff)
  API-->>UI: {suggestion}
  UI->>User: Show diff + Apply/Undo buttons
  User->>UI: Click Apply
  UI->>UI: Optimistic update (push story to undoStack)
  UI->>API: POST /api/session/apply
  API-->>UI: {ok:true}
  UI->>API: POST /api/version/snapshot
  API->>Store: Save version entry
  API-->>UI: {version}
  UI->>User: Toast “Applied. Snapshot saved.”
```

---

## Practical defaults and toggles

* **Optimistic apply**: on
* **Auto snapshot**: on
* **RAG during refinement**: off by default for MVP
* **Schema enforcement**: on, fail fast with messages
* **Undo depth**: last 20 changes
* **Version retention**: last 200 versions per story


---

### 10. Generate Developer Notes (JSON-based)

```python
def generate_dev_notes(story: dict):
    prompt = f"""You are a senior developer writing dev notes for this user story.

Story:
{json.dumps(story, indent=2)}

Task:
Suggest relevant code areas, implementation notes, or risks.

Return as JSON:
{{
  "developer_notes": [
    "Note 1",
    "Note 2",
    "Note 3"
  ]
}}
"""
    response = openai.ChatCompletion.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )

    return json.loads(response.choices[0].message['content'])
```

---

### 11. Push to ADO


```python
def format_for_ado_export(story: dict, dev_notes: dict):
    """
    Combine story + dev notes into ADO-ready export payload.
    """
    story["developer_notes"] = dev_notes.get("developer_notes", [])
    return story
```

**Validation & Guardrails**



***JSON Schema (example):***


{

  "type": "object",

  "required": ["title","description","acceptance_criteria","definition_of_done","story_points","tags"],

  "properties": {

    "title": {"type":"string","minLength":3},

    "description": {"type":"string","minLength":10},

    "acceptance_criteria": {"type":"array","items":{"type":"string"},"minItems":1},

    "definition_of_done": {"type":"array","items":{"type":"string"},"minItems":1},

    "story_points": {"type":"integer","minimum":1,"maximum":13},

    "tags": {"type":"array","items":{"type":"string"}}

  },

  "additionalProperties": false

}



---
Where to enforce:

Immediately after each LLM call (Steps 3, 5, 10)

Before Apply (Step 8)

Before ADO push (Step 11)


---

**Example final JSON payload sent to ADO API**:

```json
{
  "title": "Reset Password Functionality",
  "description": "As an admin, I want to reset user passwords so that support requests decrease.",
  "acceptance_criteria": [
    "Given I am an admin, when I navigate to User Management, then I can reset a user's password.",
    "Given I reset a password, when the user logs in, then they must use the new password."
  ],
  "definition_of_done": [
    "Code merged and reviewed",
    "Unit tests passing",
    "Deployed to staging"
  ],
  "story_points": 5,
  "tags": ["backend", "security"],
  "developer_notes": [
    "Update User Management module",
    "Trigger password reset email",
    "Audit logging required"
  ]
}
```


---

# Optional Helpers #

---

## Config Toggles

```python
config = {
    "prompt_style": "structured",   # or "natural"
    "context_source": "static"      # or "file"
}

if config["prompt_style"] == "structured":
    prompt = construct_story_prompt(inputs, context)
else:
    prompt = generate_user_story(raw_input, context)

if config["context_source"] == "static":
    context = context_snippet_static
else:
    context = read_context_from_file("project_docs/tox_dashboard.txt")
```

---

## GPT Logging Decorator

```python
def gpt_logger(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()

        prompt = args[0]
        print(f"📨 Prompt Length: {len(prompt)} characters")
        print(f"📌 Model: {kwargs.get('model', 'gpt-4')}")

        response = func(*args, **kwargs)

        duration = round(time.time() - start, 2)
        print(f"✅ Response preview: {response[:100]}...")
        print(f"⏱️ Duration: {duration} seconds")

        return response
    return wrapper

@gpt_logger
def call_openai(prompt, model="gpt-4o", temperature=0.4):
    ...
```




