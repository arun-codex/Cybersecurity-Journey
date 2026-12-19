# Cybersecurity Learning Method

This guide defines how to study every practical lesson in the Cybersecurity Journey.

## The learning rule

Do not only copy and run commands. For every practical, understand:

1. **Command** — What command or tool are we using?
2. **Action** — What exactly does it do to the data or system?
3. **Reason** — Why is it useful for cybersecurity or SOC work?
4. **Evidence** — What output proves that it worked?
5. **Conclusion** — What security meaning can we take from the result?

Use this format in daily notes:

```text
Command:
What it does:
Why a SOC analyst uses it:
Output/evidence:
Security conclusion:
```

## Example: Linux log investigation

Command:

```bash
grep -c "failed" auth.log
```

What it does:

Searches `auth.log` for lines containing `failed` and counts the matching lines.

Why a SOC analyst uses it:

Repeated failed logins may indicate incorrect credentials, a misconfigured service, or a password-brute-force attempt.

Output/evidence:

```text
3
```

Security conclusion:

The log contains three failed login events. This is a finding that may require further investigation, such as checking the username, source IP address, timestamps, and whether a successful login happened afterward.

## How every future lesson should work

Each lesson should follow this sequence:

1. Explain the security concept in simple language.
2. Show one small practical command.
3. Ask the learner to run it.
4. Explain the output together.
5. Connect the result to a real SOC investigation.
6. Increase the difficulty gradually.
7. Record confirmed evidence and remaining gaps.

## Important habits

- Never run a command without knowing its purpose.
- Prefer small, safe labs before touching real systems.
- Do not copy passwords, tokens, or private data into GitHub.
- Ask what each symbol means, including pipes (`|`), redirection (`>`), options, and paths.
- If the output is confusing, stop and explain it before continuing.
- A practical is complete only when the learner can explain both the command and the security conclusion.

## Progress standard

A topic is marked complete only when the learner can:

- Explain the main concept in their own words.
- Run the practical safely.
- Interpret the output.
- Describe how the skill helps a SOC analyst.
- Document evidence and mistakes.
