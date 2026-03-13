# Forensic Lessons from M365 Investigations

## Lesson 1: Parsed fields can be misleading
While investigating audit logs, I learned that fields like `Item.Subject` or `ParentFolderPath` often appear empty in Splunk. The real data is hidden in `_raw`. This taught me to never rely solely on parsed fields.

## Lesson 2: Operation choice defines the investigation
I initially searched under `Send`, expecting to find the reply. The correct operation was `MailItemsAccessed`, which logs when a message is opened. Understanding the difference between "send" vs "access" events was key.

## Lesson 3: Folder paths reveal attacker intent
By inspecting raw JSON, I discovered the reply was stored in `\Deleted Items`. This indicated concealment — the attacker or a rule moved the message to hide traces. Folder paths aren’t just metadata; they tell the story.

## Lesson 4: Methodology beats guessing
The workflow I developed:
**Question → Operation → Enumerate fields → Extract → Interpret.**
This systematic approach helped me solve the challenge even when initial queries failed.

## Lesson 5: Persistence is part of the process
Multiple failed queries weren’t wasted effort. Each attempt revealed something about Splunk’s behavior and Microsoft 365 audit logging. The failures were as educational as the final answer.

