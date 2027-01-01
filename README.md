# Notes Organizer

Paste messy lecture or reading notes and get a study note you could learn from without having been there. Built during an AI workshop at Maastricht University's School of Business and Economics.

![The page with its example](docs/apercu.jpg)

## Rules the tool follows

1. **Nothing is deleted.** Low-relevance lines are moved down inside the note, with the reason.
2. **Every concept is explained.** No bare bullet points: the note is the learning material, not a reminder.
3. **Links have a direction.** "A contrasts with B", not "A and B are related", and inferred links are marked as such.
4. **Gaps are listed.** The note ends with what the raw notes never said.

## What version one got wrong

The first version ranked sentences with keywords. It deleted Rawls from the notes because his sentence contained the word "examinable", and it took the city of Amsterdam for an author. The fix was one line in the brief: say **who** judges relevance. Version two asks the model to judge by meaning, against a stated learning goal.

Version two then proposed links between concepts that merely sat next to each other, such as deontology and Mill. That is why links now need a stated relation.

## Use it

`index.html` is a Claude artifact: it calls Claude through `window.claude`, and keeps notes privately for each user. Opened anywhere else, it shows the worked example but cannot organise new notes.

---

A project by Thomas Coiffet, built with Claude.
