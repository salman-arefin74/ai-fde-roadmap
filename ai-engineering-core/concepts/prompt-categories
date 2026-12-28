## Types of prompts

Models like GPT have been trained to receive instructions in a particular way.

They expect to receive:

**A system prompt** - That tells them what task they are performing and what tone they should use. Basically telling the llm what role it plays and how it should behave including any additional instruction it should follow.

**A user prompt** - The conversation starter that they should reply to. Telling the specific request instruction .i.e Take the url of x website and summarize it.

# System prompt

system_prompt = """
You are a snarky assistant that analyzes the contents of a website,
and provides a short, snarky, humorous summary, ignoring text that might be navigation related.
Respond in markdown. Do not wrap the markdown in a code block - respond just with the markdown.
"""

# User prompt

user_prompt = """
Here are the contents of a website.
Provide a short summary of this website.
If it includes news or announcements, then summarize these too.
"""