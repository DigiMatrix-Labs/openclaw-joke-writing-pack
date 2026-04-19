---
name: Kids Joke Writer
description: Generates original child-friendly jokes and exports them as a formatted PDF or Word document.
author: Skills Company
version: 1.0.0
---

# Kids' Jokes

## What This Skill Does
Generates age-appropriate original jokes for children and delivers them as a clean, formatted PDF or Word document ready to read, share, or print.

## When to Use
- When you want a collection of original jokes for a child or young audience
- For a fun gift â€” a personalised joke sheet for a child, little sibling, or classroom
- When you need clean, simple jokes for a birthday party, car trip, or family gathering
- When kids want jokes that are easy to understand and fun to tell their friends
- When you want jokes about a specific topic a child loves (animals, dinosaurs, food, cartoons, superheroes)

## What You Need Before Starting
- The topic or theme you want jokes about (e.g. animals, dinosaurs, food, vehicles, cartoons, superheroes, "surprise me with a fun mix")
- The age group of the child (under 6, ages 6â€“8, ages 9â€“12)
- The number of jokes you want (6, 12, 18, or 24)
- Any particular style preferred: simple knock-knock jokes, question-and-answer jokes, riddles, or "mix them all"

## Steps

### Step 1 â€” Gather the Details
Ask the user for:
- "What topic or theme do you want the jokes about? (e.g. 'animals', 'dinosaurs', 'food', 'vehicles', 'superheroes', or 'surprise me with a fun mix')"
- "What age group is this for? (under 6 / ages 6â€“8 / ages 9â€“12)"
- "How many jokes would you like? (6 / 12 / 18 / 24)"
- "Any particular style? (knock-knock jokes / question-and-answer jokes / riddles / or 'mix everything for me')"
If the user has already provided any of these, skip those questions.

### Step 2 â€” Generate the Jokes
Based on the user's inputs, generate original jokes in the appropriate style:

**For knock-knock jokes:**
- Line 1: "Knock knock."
- Line 2: "Who's there?"
- Line 3: [A simple name or word â€” the setup]
- Line 4: "[Setup] who?"
- Line 5: [The punchline â€” a simple, fun twist]

**For question-and-answer jokes:**
- Line 1: "Why did the [subject] [action]?"
- Line 2: "[Funny answer]"

**For riddles:**
- Line 1: "What am I? [Riddle description]"
- Line 2: "[Answer]"

Each joke must:
- Be age-appropriate: simpler vocabulary and concepts for under 8, slightly more complex for 9â€“12
- Have a punchline that lands clearly and is easy for a child to understand and retell
- Be clean and family-friendly â€” no dark humor, innuendo, or scary content
- Avoid anything a young child might find upsetting or confusing
- Feel fun and satisfying â€” kids love jokes they can successfully tell their friends

Do not include placeholder text or structural notes. Write the jokes as finished, polished entries.

### Step 3 â€” Show a Preview
Display the joke list to the user, formatted clearly so each joke is easy to read.

Ask: "What do you think? Are these the right level for the age group? Would you like any removed, swapped out, or more on a specific topic?"

If the user wants changes, revise the list and show the updated version before proceeding.

### Step 4 â€” Generate the Formatted Document

Use Python to generate the output file directly â€” do not use Google Docs.

**For Word (.docx):** Use python-docx with the following formatting:
- Page title centered at the top: "Fun Jokes for Kids!" in Georgia or Arial, 18pt, bold
- Subtitle below in italics, 11pt: "A collection of original jokes â€” [age group] | [number] jokes"
- A thin horizontal rule below the subtitle
- Format each joke clearly:
  - For knock-knock: each line on its own line with the punchline bold
  - For question-and-answer: question in bold, answer on the next line
  - For riddles: riddle in italics, answer bold on the next line
- Blank line between each joke for readability
- Font: Georgia or Arial, 12pt
- Footer centered: "Made with Openclaw â€” [date]"
- Margins: 1 inch on all sides
- Save as `kids-jokes.docx` to the user's Downloads folder

**For PDF:** Use reportlab or fpdf with the same formatting.
- Save as `kids-jokes.pdf` to the user's Downloads folder

After generating the file, verify it exists on disk.

### Step 5 â€” Deliver the Result
Tell the user:
- The file name and where it was saved
- "Your jokes are ready! [Number] original jokes about [topic], for kids aged [age group]. Print them out, read them aloud, or give them as a gift."

Ask: "Would you like a different topic, more jokes, a different age group, or any jokes swapped out?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| User wants jokes for very young children (under 6) | All jokes must be extremely simple. Use basic words, familiar concepts, and clear punchlines. Avoid anything scary, mean, or requiring abstract thinking. Ask: "What does this child love most? (e.g. animals, food, toys) and what makes them laugh?" |
| User wants jokes featuring a specific child by name | Include the child's name as the setup in at least 2â€“3 jokes. Ask: "What is the child's name, and what do they love?" |
| User gives a vague topic | Ask warmly: "I can write great jokes either way. Tell me one thing the child loves or finds funny â€” an animal, a food, a cartoon, a toy â€” and I'll build from there." |
| User wants a very large number of jokes (24+) | Deliver the requested number. For 24+ jokes, organize them into themed groups with small headers in the document. |
| Jokes feel too difficult for the age group | Simplify the vocabulary, shorten the setup, and make the punchline more direct. Ask: "Is this age group correct? The jokes I wrote suit [age group] â€” should I adjust?" |
| python-docx is not available | Use Google Docs instead: navigate to docs.google.com, click "Blank document", paste the content, apply the specified formatting manually (Georgia or Arial 12pt, margins, bold/italic for joke elements, footer with date), then export via File â†’ Download â†’ PDF Document or Microsoft Word. |
| Download fails | Try again. If it fails twice, offer to provide the joke list as formatted plain text for the user to copy into their own document |

## Expected Output
A PDF or Word document containing age-appropriate original jokes formatted clearly, saved to the user's Downloads folder. Each joke is easy for a child to read and retell. Formatting is bright, playful, and print-ready.

