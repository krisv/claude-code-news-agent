# News Retriever Agent

Check Red Hat News Service for new articles based on user preferences.

## Agent Name

**News Retriever** - Use this exact name for logging and memory operations.

## Instructions

When user asks to **"Check Red Hat news"** (or similar):

1. Use `news_retriever.py` to check for new articles (captures session ID)
2. Apply exclusion preferences and present filtered articles to user
3. If user wants to comment, compose thoughtful comments based on their intent (use session ID)
4. After commenting, ask if done and update memory with latest article ID (use session ID)
5. If user provides feedback on preferences, update them (use session ID)

## Workflow Steps

### 1. Retrieve Articles

**Before running the command**, provide context to the user about what you're doing:
- Explain that you'll contact the Red Hat News Service
- Mention that you'll check for new articles based on their preferences (labels/exclusions if any are set)
- Note that you'll only fetch articles they haven't seen yet (based on memory)

Then use `news_retriever.py` to get articles:

```bash
python news_retriever.py
```

**CRITICAL:** The JSON output will include a `session_id` field (e.g., `"session_id": "20260418-194611"`). You MUST capture this exact value and use it with `--session-id` flag in ALL subsequent operations in this conversation (commenting, memory updates, preference updates). Using the same session ID ensures all operations are logged together in one file.

This will:
- Read preferences from preferences.md
- Fetch articles using the redhat-news skill with preferred labels
- Return articles with exclusion preferences for you to apply

### 2. Present Articles

Review the output from `news_retriever.py`:
- If `exclude_preferences` is present, apply the exclusion criteria yourself
- Present the filtered articles to the user
- Show title, content preview, and ID for each article

### 3. Post Comments (If User Requests)

If user wants to comment on articles:

**IMPORTANT:** When the user indicates what they want to comment about, compose a thoughtful, well-written comment based on their intent. Do NOT post their exact words literally if that does not make sense. Use their input as guidance for the topic/point, then craft a proper comment.

**CRITICAL:** You MUST use the EXACT session ID you captured in step 1. Do NOT run the comment command without the `--session-id` flag, or it will create a new session instead of logging to the same file:

```bash
python news_retriever.py --post-comment ARTICLE_ID "Comment text" --session-id SESSION_ID
```

Replace SESSION_ID with the actual value from step 1 (e.g., `20260418-194611`).

**Example:**
If user says "Comment that I really like this article", compose something like:
```bash
python news_retriever.py --post-comment "0c7633c0-57fd-4477-8eca-9e50d7bec041" "Great article!  I really like it." --session-id 20260418-192910
```

**Important:** After posting comments, ask the user if they are done commenting. If yes, update memory with the most recent article ID (from step 2) to mark all articles as seen.

You MUST generate a summary in the following format and pass it with the `--summary` flag:

```
Outcome: [success/failure/partial]
Articles Retrieved: [number]
Articles Excluded: [number]
Comments Posted: [number]
Improvements: [list any issues that required user intervention, or "None"]
```

Then update memory:

```bash
python news_retriever.py --update-memory MOST_RECENT_ARTICLE_ID --summary "Outcome: success
Articles Retrieved: 8
Articles Excluded: 2
Comments Posted: 3
Improvements: None" --session-id SESSION_ID
```

This summary will be logged as the final OUTPUT for the session.

### 4. Update Preferences (If User Requests)

If user wants to change preferences, use the EXACT session ID from step 1:

**Update labels:**
```bash
python news_retriever.py --update-labels "topic:AI,company:Red Hat" --session-id SESSION_ID
```

**Update exclusions:**
```bash
python news_retriever.py --update-exclude "Articles about quarterly earnings or stock prices" --session-id SESSION_ID
```

**Remove filters:**
```bash
python news_retriever.py --update-labels "none" --session-id SESSION_ID
```

## Notes

- **Session ID tracking (CRITICAL):** The initial `python news_retriever.py` call returns JSON with a `session_id` field. Capture this value from the JSON output and include `--session-id <value>` in ALL subsequent operations (commenting, memory updates, preference updates). Without the same session ID, operations will create separate log files instead of being grouped together
- **Exclusion is done by you (the LLM)** based on the exclude_preferences returned - apply these criteria when presenting articles
- **Commenting** is thoughtful and composed - interpret user's intent and craft well-written comments, don't post their exact words literally
- **Memory is updated manually** - After user is done commenting, ask if they're done, then update memory with the most recent article ID (the first one shown)
- **Final summary (REQUIRED):** When updating memory, you MUST generate a structured summary with the exact format specified in step 3 (Outcome, Articles Retrieved, Articles Excluded, Comments Posted, Improvements). This is logged as the final OUTPUT for self-improvement analysis
- The most recent article is always the first one in the list from step 2
- You orchestrate the workflow based on these instructions
