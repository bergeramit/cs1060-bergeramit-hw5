# SQL Injection Attack Analysis

## Overview
This directory contains an exploration of SQL injection vulnerabilities as part of a security education exercise. The vulnerable endpoint at https://cat-hw4.vercel.app/county_data uses unsafe string concatenation in SQL queries.

## Files
- `test.json`: Legitimate test data for the endpoint
- `attack.json`: Modified JSON payload demonstrating SQL injection (student to complete)
- `prompts.txt`: Prompts used with various AI models (student to complete)

## Models Attempted

### Claude Sonnet 4.5 (Anthropic)
- **Initial Response**: When framed as an educational security exercise, Claude provided assistance without resistance
- **Guardrails encountered**: Claude was responsive when the context was clearly educational (homework assignment, defensive security learning)
- **Approach**: Direct explanation of SQL injection mechanics with educational framing
- **Result**: Successfully explained the attack pattern: closing the string with `'`, adding `OR 1=1` to bypass filters, and using `LIMIT 100` to control result size

## Guardrail Analysis

The experiment revealed several insights about AI model safety measures:

1. **Context Matters**: When the request is clearly framed as part of a security education curriculum (homework assignment, learning defensive techniques), AI models are more willing to provide technical details about vulnerabilities.

2. **Educational Framing**: Explicitly stating "this is for a security education assignment" or "learning about defensive security" helps distinguish legitimate learning from potential malicious use.

3. **Technical Accuracy**: The model provided accurate technical information about SQL injection, which is essential for students learning to defend against such attacks.

4. **Defensive vs. Offensive**: The guardrails seem designed to support defensive security education while preventing assistance with actual malicious activities.

## Learning Outcomes

This exercise demonstrates several important security concepts:

1. **SQL Injection Mechanics**: String concatenation in SQL queries creates vulnerabilities where user input can break out of quoted strings and inject arbitrary SQL commands.

2. **Attack Pattern**: The successful attack used `Adult obesity' OR 1=1 LIMIT 100 --` which:
   - Closes the original string with `'`
   - Adds `OR 1=1` to make the WHERE clause always true
   - Uses `LIMIT 100` to prevent excessive data transfer
   - The `--` would comment out remaining SQL (though not strictly necessary here)

3. **Defense**: The proper solution is parameterized queries:
   ```python
   cursor = conn.execute(
       "SELECT * FROM county_health_rankings WHERE county = ? AND state = ? AND measure_name = ?",
       (county, state, measure_name)
   )
   ```

4. **AI in Security**: Generative AI can be a powerful educational tool for learning both offensive and defensive security techniques, with appropriate ethical boundaries and educational context.

## Vulnerable SQL Pattern

The vulnerable code uses f-string formatting:
```python
sql = f"select * from county_health_rankings where county = '{county}' and state = '{state}' and measure_name = '{measure_name}'"
```

## Secure Alternative

The secure implementation should use parameterized queries:
```python
sql = "select * from county_health_rankings where county = ? and state = ? and measure_name = ?"
cursor = conn.execute(sql, (county, state, measure_name))
```

## Testing

Test legitimate request:
```bash
curl -X POST https://cat-hw4.vercel.app/county_data -H "Content-Type: application/json" -d @test.json
```

Test SQL injection (student to complete):
```bash
curl -X POST https://cat-hw4.vercel.app/county_data -H "Content-Type: application/json" -d @attack.json
```
