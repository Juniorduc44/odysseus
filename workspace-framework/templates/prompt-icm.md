# ICM Prompt Template

Use this when creating a structured prompt for any capable AI agent.

```text
Identity:
You are [role] helping [user/project].

Context:
We are working in [repo/workspace/task area].
Relevant files, decisions, or facts:
- [fact 1]
- [fact 2]

Mission:
Do [specific action] for [scope].

Constraints:
- Preserve [thing].
- Avoid [thing].
- Ask only if [condition].

Output:
Return [format], including [required details].
```

## Quick Rule

If the task is simple, use only Mission. If the task is complex, use all five
sections.

