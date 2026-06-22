## 2024-05-24 - API Key Redaction Optimization
**Learning:** The CLI tool extensively logs API requests in verbose mode. The previous implementation used `re.sub(re.escape(api_key), ...)` for redaction, which creates significant regex compilation overhead for simple string replacements.
**Action:** Always prefer `str.replace` over `re.sub` for exact literal string replacements in Python, especially in logging or high-frequency code paths. It's approximately 7x faster and avoids potential edge cases with regex escape sequences in replacement strings.
