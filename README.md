# TechBot: Rule-Based Chatbot

A rule-based chatbot in Python that understands user messages through regular-expression pattern matching and replies with canned or dynamic answers. It works in the terminal and in a small Tkinter chat window.

Built for the TechGuide AI Internship (Project 1) as an introduction to natural language processing and conversation flow.

## Features
- **20 rules** matched in priority order (first match wins): greetings, goodbye, small talk, time, date, jokes, fun facts, feelings, thanks, weather and more
- **Conversation memory:** remembers your name and the last intent (`Context` dataclass)
- **Safe calculator:** evaluates expressions like `calculate 25*4+10` using Python's `ast` module instead of `eval`, supports `+ - * / % ^`, rejects unsafe or oversized input
- **AI Q&A:** answers "What is AI / machine learning / NLP / a chatbot?"
- **Input cleaning:** lowercases text and removes punctuation before matching
- **Fallback replies** when no rule matches
- **Chat logging** with timestamps to `chat_log.txt`
- **Two interfaces:** terminal and Tkinter GUI (`--gui`)

## How it works
1. The message is cleaned (lowercase, punctuation removed).
2. Each rule's regex patterns are checked in order.
3. The first match either returns a random canned reply or calls a handler function (time, maths, name memory).
4. If nothing matches, a fallback reply is returned.

## Run
```bash
python chatbot.py          # terminal
python chatbot.py --gui    # chat window
```
No extra libraries needed (Python 3.8+, Tkinter ships with Python).

## Example conversation
```
You   : hello
TechBot: Hello! Good evening. How can I help you today?
You   : my name is Azim
TechBot: Nice to meet you, Azim! I'll remember your name.
You   : what time is it
TechBot: The current time is 08:48 PM.
You   : Calculate 25*4+10
TechBot: 25*4+10 = 110
You   : bye
TechBot: See you later, Azim! Take care.
```
<!-- Add a screenshot of your chat window: ![demo](demo.png) -->

## Limitations
- Matching is keyword-based, so small variations can fail: "tell jokes" (plural) and a typo like "what is yourr name" fall back to the default reply
- Rule order matters: "what are you doing" is answered by the "who are you" rule
- No machine learning and no context beyond the stored name

## Future improvements
- Fuzzy matching with `difflib` to handle typos and plurals
- More intents and multi-turn context
- A small ML intent classifier (scikit-learn) for comparison with the rule-based approach

## Author
Mohd Azim · [LinkedIn](https://www.linkedin.com/in/mohd-azim-697514378)
