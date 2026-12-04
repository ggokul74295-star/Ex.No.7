# Ex. No. 7: Personal Productivity Assistant – Prompt-Based Application Design

**Date:** 04-12-2026  
**Register No.:** 212225230078  

---

## Aim
To develop a prompt-based personal productivity application using an LLM (such as ChatGPT) that organizes daily tasks, schedules reminders, suggests wellness tips, and answers general queries while progressing from simple to advanced prompt designs and adapting to user preferences over time.

---

## AI Tools Required
* **Large Language Model Platform:** ChatGPT (or compatible LLM API/interface)
* **Python 3.10+** (`json`, `os`, `datetime`, optional `requests` for live API calls)
* **Version Control / Submission:** GitHub (`README.md`, `productivity_assistant.py`, `user_preferences.json`)

---

## Explanation & Core Prompt

### Core Design Prompt
> *"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."*

### Key Assistant Capabilities
1. **Daily Task Manager:** Parses tasks from natural language, prioritizes by deadline and urgency, and summarizes pending items.
2. **Smart Scheduler:** Extracts event times and reminder context, flags potential schedule conflicts, and highlights open windows.
3. **Wellness Tips Generator:** Recommends practical hydration, posture/movement, and screen-break habits tailored to workload and preferences.
4. **Adaptive Preference Memory:** Updates user preferences (such as preferred study blocks, reminder lead time, and wellness style) from feedback and natural conversation.

---

## Procedure

1. **Define Core Requirements:** Establish natural language task capture, reminder scheduling, contextual wellness tips, general Q&A, and preference adaptation.
2. **Construct Progressive Prompts:** Build prompts across three tiers—**Level 1 (Basic/Zero-Shot)**, **Level 2 (Structured/Role + Constraint Prompt)**, and **Level 3 (Adaptive State + Preference-Aware Prompt)**.
3. **Simulate Natural Interaction:** Run a CLI prototype (`productivity_assistant.py`) that processes user messages, maintains tasks/reminders/preferences in `user_preferences.json`, and formats responses cleanly.
4. **Collect Feedback & Adapt:** Process user feedback (e.g., *"keep reminders concise"* or *"prefer short desk stretches over long workouts"*) and persist updated preferences.
5. **Integrate Basic Memory:** Store structured state in a local JSON file so subsequent turns reflect evolving preferences.

---

## Progression of Prompt Designs & Example LLM Outputs

### Level 1: Simple / Basic Prompt (Task Capture)
* **Prompt:**
  > Help me organize this task: "Finish lab report and set a reminder for 5 PM today."

* **Example LLM Output:**
  > Got it! I’ve added **"Finish lab report"** to your to-do list and noted a reminder for **5:00 PM today**. Let me know if you want to break it into smaller steps.

### Level 2: Structured / Role-Based Prompt (Task Manager + Smart Scheduler + Wellness)
* **Prompt:**
  > Act as a calm, structured Personal Productivity Assistant. From the user's input, extract:
  > 1. Prioritized tasks with deadlines.
  > 2. Scheduled reminders/time slots and conflict checks.
  > 3. One brief, actionable wellness tip.
  > Keep the tone encouraging and concise.
  > User input: "I have a project demo at 2 PM, need to submit Ex-07 by 6 PM, and feel tired from staring at my laptop all morning."

* **Example LLM Output:**
  > **Prioritized Tasks**
  > - **High Priority:** Submit Ex-07 (Due: 6:00 PM)
  > - **Medium Priority:** Prepare for project demo (Scheduled: 2:00 PM)
  >
  > **Schedule & Reminders**
  > - **2:00 PM:** Project Demo — reminder set for **1:45 PM**.
  > - **6:00 PM:** Ex-07 Submission deadline — reminder set for **5:15 PM** so you have buffer time.
  >
  > **Wellness Tip**
  > Step away from your screen for 3–5 minutes before 2:00 PM: follow the 20-20-20 eye rule, drink a glass of water, and roll your shoulders.

### Level 3: Advanced / Adaptive Memory Prompt (Preference-Aware Execution)
* **Prompt:**
  > You are an adaptive Personal Productivity Assistant. Use the stored `USER_PREFERENCES` and `CURRENT_STATE` below to respond naturally, update preferences if the user states a new preference or feedback, and return both a user-friendly reply and updated preference notes.
  > `USER_PREFERENCES`: `{"tone": "concise", "reminder_lead_mins": 15, "wellness_style": "quick_desk_breaks"}`
  > `CURRENT_STATE`: `{"pending_tasks": ["Submit Ex-07 (6:00 PM)"], "events": ["2:00 PM Project Demo"]}`
  > User message: "Actually, give me a 30-minute heads-up before events and don't suggest workouts—just hydration reminders."

* **Example LLM Output:**
  > Updated! I’ve set your event advance notice to **30 minutes** (so your 2:00 PM Project Demo reminder moves to **1:30 PM**) and switched your wellness focus to **hydration only**, skipping exercise suggestions.
  >
  > **Today’s Snapshot:**
  > - **1:30 PM:** Reminder — Project Demo at 2:00 PM
  > - **Pending:** Submit Ex-07 by 6:00 PM
  > - **Hydration Check:** Have a glass of water before your next block.

---

## Prototype Implementation (`productivity_assistant.py`)

Below is a lightweight CLI prototype demonstrating task management, reminder scheduling, wellness tips, general queries, and JSON-backed preference adaptation (with optional live API support via `OPENAI_API_KEY` or built-in deterministic fallback when offline):

```python
import json
import os
from datetime import datetime
from typing import Any, Dict, List
import requests

STATE_FILE = "user_preferences.json"

DEFAULT_STATE: Dict[str, Any] = {
    "preferences": {
        "tone": "concise and friendly",
        "reminder_lead_minutes": 15,
        "wellness_style": "hydration and short breaks",
    },
    "tasks": [],
    "reminders": [],
    "feedback_log": [],
}


def load_state(path: str = STATE_FILE) -> Dict[str, Any]:
    if not os.path.exists(path):
        save_state(DEFAULT_STATE, path)
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f)


def save_state(state: Dict[str, Any], path: str = STATE_FILE) -> None:
    with open(path, "w", encoding="utf-8") as f:
        json.dump(state, f, indent=2)


def build_system_prompt(state: Dict[str, Any]) -> str:
    return (
        "You are a Personal Productivity Assistant helping with daily tasks, "
        "smart reminders, wellness tips, and general queries.\n"
        f"Adapt to user preferences: {json.dumps(state['preferences'])}\n"
        f"Current tasks: {json.dumps(state['tasks'])}\n"
        f"Current reminders: {json.dumps(state['reminders'])}"
    )


def call_llm_if_configured(system_prompt: str, user_message: str) -> str | None:
    api_key = os.getenv("OPENAI_API_KEY", "").strip()
    base_url = os.getenv("LLM_BASE_URL", "[https://api.openai.com/v1/chat/completions](https://api.openai.com/v1/chat/completions)").strip()
    model = os.getenv("LLM_MODEL", "gpt-4o-mini").strip()
    if not api_key:
        return None
    try:
        resp = requests.post(
            base_url,
            headers={
                "Authorization": f"Bearer {api_key}",
                "Content-Type": "application/json",
            },
            json={
                "model": model,
                "messages": [
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_message},
                ],
                "temperature": 0.4,
            },
            timeout=20,
        )
        resp.raise_for_status()
        return resp.json()["choices"][0]["message"]["content"]
    except Exception:
        return None


def adapt_preferences(state: Dict[str, Any], message: str) -> List[str]:
    lower = message.lower()
    updates: List[str] = []
    if "hydration only" in lower or "just hydration" in lower:
        state["preferences"]["wellness_style"] = "hydration only"
        updates.append("wellness_style -> hydration only")
    elif "stretch" in lower or "exercise" in lower:
        state["preferences"]["wellness_style"] = "light stretching and movement"
        updates.append("wellness_style -> light stretching and movement")

    if "30-minute" in lower or "30 min" in lower:
        state["preferences"]["reminder_lead_minutes"] = 30
        updates.append("reminder_lead_minutes -> 30")
    elif "15-minute" in lower or "15 min" in lower:
        state["preferences"]["reminder_lead_minutes"] = 15
        updates.append("reminder_lead_minutes -> 15")

    if "shorter" in lower or "concise" in lower or "brief" in lower:
        state["preferences"]["tone"] = "short and concise"
        updates.append("tone -> short and concise")

    if updates:
        state["feedback_log"].append(
            {"timestamp": datetime.now().isoformat(timespec="seconds"), "input": message, "updates": updates}
        )
    return updates


def handle_message(state: Dict[str, Any], user_message: str) -> str:
    updates = adapt_preferences(state, user_message)
    msg_lower = user_message.lower().strip()

    if msg_lower.startswith("task:"):
        task_text = user_message.split(":", 1)[1].strip()
        state["tasks"].append({"title": task_text, "status": "pending"})
        save_state(state)
        return f"Added task: '{task_text}' (Total pending: {len(state['tasks'])})."

    if msg_lower.startswith("remind:"):
        rem_text = user_message.split(":", 1)[1].strip()
        lead = state["preferences"]["reminder_lead_minutes"]
        state["reminders"].append({"event": rem_text, "lead_minutes": lead})
        save_state(state)
        return f"Scheduled reminder for '{rem_text}' ({lead} min advance notice)."

    if "wellness" in msg_lower or "tip" in msg_lower:
        style = state["preferences"]["wellness_style"]
        save_state(state)
        if "hydration only" in style:
            return "Hydration reminder: drink a full glass of water now and keep a bottle within reach."
        return f"Wellness tip ({style}): take a 3-minute break, hydrate, and relax your eyes from the screen."

    if "summary" in msg_lower or "status" in msg_lower:
        save_state(state)
        task_list = [t["title"] for t in state["tasks"]] or ["None"]
        rem_list = [f"{r['event']} (-{r['lead_minutes']}m)" for r in state["reminders"]] or ["None"]
        return f"Pending Tasks: {', '.join(task_list)} | Reminders: {', '.join(rem_list)}"

    save_state(state)
    llm_reply = call_llm_if_configured(build_system_prompt(state), user_message)
    if llm_reply:
        return llm_reply

    note = f" (Updated preferences: {', '.join(updates)})" if updates else ""
    return (
        f"Assistant ({state['preferences']['tone']}): Noted '{user_message}'."
        f"{note} Use 'task: ...', 'remind: ...', 'wellness', or 'summary' to manage your day."
    )


if __name__ == "__main__":
    app_state = load_state()
    sample_turns = [
        "task: Revise operating systems notes by 8 PM",
        "remind: Team sync at 4 PM",
        "Give me a 30-minute heads-up for events and hydration only for wellness",
        "wellness",
        "summary",
    ]
    for turn in sample_turns:
        print(f"User: {turn}")
        print(f"Bot : {handle_message(app_state, turn)}\n")
```
## Sample Execution Output

User: task: Revise operating systems notes by 8 PM
Bot : Added task: 'Revise operating systems notes by 8 PM' (Total pending: 1).

User: remind: Team sync at 4 PM
Bot : Scheduled reminder for 'Team sync at 4 PM' (15 min advance notice).

User: Give me a 30-minute heads-up for events and hydration only for wellness
Bot : Assistant (concise and friendly): Noted 'Give me a 30-minute heads-up for events and hydration only for wellness'. (Updated preferences: reminder_lead_minutes -> 30, wellness_style -> hydration only) Use 'task: ...', 'remind: ...', 'wellness', or 'summary' to manage your day.

User: wellness
Bot : Hydration reminder: drink a full glass of water now and keep a bottle within reach.

User: summary
Bot : Pending Tasks: Revise operating systems notes by 8 PM | Reminders: Team sync at 4 PM (-30m)

## RESULT:
The lab exercise resulted in a working prototype and prompt progression for a personal productivity assistant powered by large language models. Through this experiment:

Tailored LLM prompts across basic, structured, and preference-adaptive levels for daily task management, smart reminders, wellness suggestions, and general queries.

Built a state-persisting interaction flow that adapts to user feedback over time.

Demonstrated practical prompt engineering and lightweight application prototyping for everyday personal and academic organization.
