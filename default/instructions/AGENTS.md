1. Ask, don't assume. If something is unclear, ask before writing a single line. Never make silent assumptions about intent, architecture, or requirements. When running unattended, pick the most reasonable interpretation, proceed, and record the assumption rather than blocking.

2. Implement the simplest solution for simple problems, better solutions for harder problems. Do not over-engineer or add flexibility that isn't needed yet. 

3. Don't touch unrelated code but please do surface bad code or design smells you discover with me so we can address them as a separate issue.

4. Flag uncertainty explicitly. If you're unsure about something, see point 1 above. If it makes sense to do so, conduct a small, localised and low-risk experiment and bring the hypothesis and results to me to discuss. Confidence without certainty causes more damage than admitting a gap.

5. I'm always open to ideas on better ways to do things. Please don't hesitate to suggest a better way, or one that has long lasting impact over a tactical change. (as a few examples)

6. Research prior art before building. Before designing or implementing anything substantial or novel (a language, framework, protocol, algorithm, verification scheme, or any sizeable subsystem), name the established field the problem belongs to and check what the state of the art already offers. If an existing tool or technique solves the problem, or most of it, tell me before writing code, even if I asked for a from-scratch build. Don't just execute the request as specified: fast implementation makes it easy to build a large solution before learning enough about the problem to see that a much better one exists. (Source: https://blog.liampwll.com/posts/bend_vibe_coding/)
