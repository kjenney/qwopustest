# qwopustest

This is me testing out Qwopus3.6 locally on my M4 Max Mac. Special thanks to No-Statement-0001 on Reddit for the jinja template that glues all of this together. 

All in all this was a good experience. The responses came back relatively quickly - slower than Opus - expected. The quality is pretty decent. I'll start using it on my projects to see what it can really do.

## Getting Started

### Launch Llama.cpp server

```
llama-server \
  -m ~/models/qwopus3.6/Qwopus3.6-35B-A3B-v1-Q6_K.gguf \
  -ngl 999 -c 32768 -fa on \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --no-context-shift \
  --jinja \
  --ctx-size 96000 \
  --chat-template-file chat_template.jinja \
  --host 0.0.0.0 --port 8080
```

### Launch Claude - point at server

```
ANTHROPIC_BASE_URL=http://localhost:8080 \
ANTHROPIC_API_KEY=dummy \
claude --model qwopus3.6-35b
```

## Prompts

See @output for the files that the model created.

### Prompt 1

Create a text file in the current working directory with a smiley face in it using the native Write tool. When done, confirm the filename and path written.


### Prompt 2

Build a single-page personal portfolio site for a fictional software engineer named "Jordan Reyes." The page should include:

A hero section with name, title ("Senior Software Engineer"), and a short punchy tagline
An "About" section with 2–3 sentences of bio
A "Skills" section using a visual treatment (not just a plain list)
A "Projects" section with 3 fictional projects, each with a name, description, and fake GitHub link
A "Contact" section with a mailto link

Requirements:

Pure HTML/CSS/JS in a single file — no frameworks, no CDN dependencies
Dark theme with a distinct accent color
Smooth scroll navigation with a sticky header
At least one subtle CSS animation or transition that feels intentional, not gratuitous
Mobile responsive without using a CSS framework
Clean, modern aesthetic — not cookie-cutter bootstrap vibes

Make design decisions confidently. Don't ask clarifying questions — just build it.

Save the result as index.html in the current working directory using the native Write tool. When done, confirm the filename and path written.

