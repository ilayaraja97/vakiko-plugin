# Vakiko Plugin

Official Vakiko plugin for Claude. It connects to Vakiko's remote MCP server and bundles three workflow skills:

- **brainstorm-trip**: structured travel discovery and preference capture.
- **plan-and-edit-trip**: destination research, drafting or importing an itinerary, and targeted edits.
- **review-and-score-trip**: logistics findings, a score out of 100, and accepting findings with a reason.

## Other AI models

Three Vakiko tools pass your request to another AI model, which writes part of the answer. Vakiko makes these calls from its own servers through [OpenRouter](https://openrouter.ai), which sends them on to the company that runs the model:

- `import_itinerary` and `write_new_version`: an OpenAI model reads the plan text you send and turns it into a structured itinerary.
- `score_itinerary`: a model reached through OpenRouter judges the itinerary and writes the score and its reasons.

The text you send and the trip it concerns go to OpenRouter and that model's provider. All other tools, including `edit_itinerary`, `get_trip`, `show_findings` and `search_trip_knowledge_base`, answer from Vakiko's own data and checks without another AI model. See the [privacy policy](https://vakiko.app/privacy).

For installation and usage, see the [Vakiko docs](https://vakiko.app/docs).
