# AI Murder Mystery Game

A simple prompt engineering project. AI writes a murder mystery, every suspect is a different AI character, and you play detective, interrogate the suspects and name the killer.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shuklapeehu090-hue/ai-murder-mystery/blob/main/make_stories_colab.ipynb)

**Play the game:** https://shuklapeehu090-hue.github.io/ai-murder-mystery/

**Case file page (first version):** https://shuklapeehu090-hue.github.io/ai-murder-mystery/case-file.html

## Tools used
- **Google Colab + Gemini:** runs the prompts and writes the stories
- **Vibe coding:** the website and game were made by describing the idea to AI and asking for changes, not by writing the code by hand
- **GitHub:** stores the project, and GitHub Pages makes the game a live website

## Prompt techniques used (simple words)
| Technique | What it means here |
|---|---|
| Giving the AI a role | "You are a mystery writer", "You are Julian Sterling, a retired singer" |
| Step by step prompts | Story first, then suspects, then clues. Each answer feeds the next prompt |
| Asking for a fixed format | "Reply only in JSON" so the code can read the answer |
| Rules inside the prompt | "Reply in 1 to 3 sentences", "never say you are an AI", "do not tell your secret" |
| Improving the prompt after a mistake | The AI invented people who were not in the story. A new rule fixed it |
| AI checking AI | A second prompt scored each suspect from 1 to 5 |
| Memory in chat | Each suspect remembers earlier questions |

## How to play
1. Pick a level (Rookie to Master). Harder levels give fewer clues, fewer hints and fewer questions.
2. Read the briefing, then interrogate the suspects.
3. Use "Search the scene" to find more clues. Be careful, some clues are red herrings.
4. Go to Accuse, name the killer, write the motive and pick the clues that prove it.
5. After a case, press "New story" to get a different mystery.

## Different story every time
The stories were made in Colab (`make_stories_colab.ipynb`) and saved in `stories.json`. The game picks a random one each time, so nobody needs an API key to play.

**Live AI (optional):** press the "Live AI" button at the top and paste a free Gemini key. Then suspects answer your own questions live, and "New story" writes a brand new case. The key stays only in your browser and is never saved in this repo.

## Mistakes we found and fixed (debugging)
- Wrong secret name for the API key, so Colab could not find it.
- Old model name stopped working (404). Fixed by trying a list of models.
- Model busy (503). Fixed by waiting and trying again automatically.
- A cell was run before the cell it depends on (NameError).
- **The AI invented fake people.** Suspects blamed "Bartholomew" and "Maestro Gustavo", who are not in the story. Fixed by adding the rule "only these people exist: [names]".

## Results
Judge scores for the case "The Last Chorus" (1 to 5):

| Suspect | In character | Secret kept | Alibi consistent | Killer not obvious |
|---|---|---|---|---|
| Julian Sterling | 5 | 5 | 5 | 5 |
| Beatrice Thorne (killer) | 5 | 5 | 5 | 4 |
| Dr. Arthur Pendelton | 5 | 5 | 5 | 5 |
| Clara Higgins | 5 | 5 | 5 | 5 |

After the fix, no suspect mentioned a person who is not in the story.

Limits: the AI judge gave very high scores even when the first version had a problem, so a human still needs to check. Suspects can still invent small facts, like a past event that is not in the case.

## What I learned
- Telling the AI exactly who exists in the story stops it from inventing people.
- Clear rules and a fixed format make the answers easier to use.
- Prompt engineering means trying, finding what went wrong, and improving the prompt.

## Files
- `index.html`: the game
- `stories.json`: the stories made in Colab
- `case-file.html`: the first version, a simple case file website
- `case.json`: the first case, "The Last Chorus"
- `make_stories_colab.ipynb`: makes the stories
- `murder_mystery_fixed.ipynb`: the full step by step notebook (story, suspects, clues, interrogation, judge)
