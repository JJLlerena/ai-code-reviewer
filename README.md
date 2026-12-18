# AI Code Reviewer
Paste in a code snippet and get a structured review: bugs, security issues, and suggested improvements, powered by Anthropic's Claude API.

**Live demo:** TODO: add URL
**Demo video:** TODO: add link

<!-- TODO: add a screenshot, e.g. ![Review results](docs/screenshot.png) -->

### Features 
* Results split into Bugs
* Security, and Suggestions
* testing

### Tech Stack
<table style="width: 100%">
    <tr>
        <th style="width: 30%">Field</th>
        <th>Tools</th>
    </tr>
    <tr>
        <td>Frontend</td>
        <td>React, Typescript, Vite</td>
    </tr>
    <tr>
        <td>Backend</td>
        <td>Node.js, Express, Typescript</td>
    </tr>
    <tr>
        <td>AI</td>
        <td>Anthropic Claude API (claude-haiku-4-5-20251001)</td>
    </tr>
</table>

### How it works
1. The React app sends the code to ``` POST/api/review```
2. The Express server passes it to Claude with a system prompt that requires a fixed JSON shape.
3. The server strips any stray Markdown code fences and parses the JSON.
4. The frontend renders each finding as a card.

The API key stays on the server and is never sent to the browser.

### Response shape
``` json
{
  "bugs": [
    { "id": 1, "type": "...", "severity": "high", "description": "...", "recommendation": "..." }
  ],
  "security": [
    { "id": 1, "type": "...", "severity": "critical", "description": "...", "recommendation": "..." }
  ],
  "suggestions": [
    { "id": 1, "category": "...", "description": "...", "recommendation": "...", "priority": "low" }
  ]
}
```

### Getting started

<h3 style="font-size: 16px">Prerequisites</h3>

* Node.js (TODO: minimum version)
* An Anthropic API key

<h3 style="font-size: 16px">Install and run</h3>

``` bash
git clone TODO-repo-url
cd TODO-repo-folder

# Backend
cd server            # TODO: confirm folder name
npm install
echo "ANTHROPIC_API_KEY=your_key_here" > .env
npm run dev          # TODO: confirm script

# Frontend (second terminal, from the repo root)
cd client            # TODO: confirm folder name
npm install
npm run dev
```
Keep ```.env``` in ```.gitignore.```

### Design decisions
* **A backend instead of calling Claude from the browser:** keeps the API key private
* **A fixed JSON schema:** lets the UI render findings consistently instead of displaying free-form text
* **Claude Haiku:** TODO: your reason, in your own words.

### Limitations
* Reviews are AI-generated. They can miss real vulnerabilities or report false ones, so this does not replace human review or dedicated security tools.
* Submitted code is sent to Anthropic's API. Do not paste secrets or confidential code.

### Roadmap
* TODO: list only what you actually plan to build