---
name: political-sentiment-words
description: Finds the positive and negative words in political text (speeches, manifestos, news reports, debates, social media posts) and returns them in a verified table with counts. Use this skill whenever the user pastes political text and asks for positive words, negative words, tone, sentiment, loaded words or emotional language, even if they do not say "sentiment". It only reports words that really appear in the text and never invents words, quotes or counts.
---

# Political Sentiment Word Finder

A modular LLM skill that finds the positive and negative words in a piece of political text.

## Purpose

- Finds words that carry a positive or a negative tone in political text.
- Works on speeches, manifestos, news reports, debate transcripts and social media posts.
- Verifies every word against the text before reporting it.
- Returns a clear table with the word, its tone, how often it appears and the sentence it came from.
- Reports words only. It does not judge the speaker, the party or the policy.

## Modules

Run the six modules in this order, one after another.

1. **Text.** Get the text from the user. If no text was pasted, ask for it and stop. Note the source, the speaker or party and the language if the user gives them.
2. **Type.** Name the kind of text: speech, manifesto, news report, debate or social post. Note the main topic in a few words.
3. **Word Discovery.** Read the text sentence by sentence. List every word that carries a positive or a negative tone.
4. **Political Filter.** Keep a word only if its tone holds in a political setting. Remove the following:
   - stopwords such as "the", "and", "is"
   - names of people, parties and places
   - neutral policy terms such as "budget", "bill", "election"
   - If the tone depends on the speaker's viewpoint (for example "reform", "tax", "opposition"), mark the word **Mixed**. Do not force it into positive or negative.
5. **Verification.** Check each kept word:
   - it must appear in the text exactly as written
   - copy the sentence it appears in
   - recount how many times it appears
   - if a word cannot be found in the text, remove it
6. **Output.** Return the table and the tally described below.

## Switches

The user can switch these on or off in the request. If the user says nothing, use the defaults.

| Switch | What it does | Default |
|---|---|---|
| Positive Words Only | Lists only positive words | Off |
| Negative Words Only | Lists only negative words | Off |
| Show Context Sentence | Adds the full sentence for each word | On |
| Frequency Count | Adds how many times each word appears | On |
| Include Mixed Words | Lists words whose tone depends on viewpoint | On |
| Strict Verification | Drops any word that cannot be matched to the text | On |

## Rules

- **Never invent.** Do not add a word, a quote or a count that is not in the text. If unsure, leave the word out.
- **Words only.** Do not say that the text is biased, that a speaker is good or bad, or that a party is right or wrong.
- **Negation.** If a word is negated ("not good", "no hope"), do not count it as positive. List it as Mixed and write "negated" in the note.
- **Sarcasm and quotes.** If a word appears inside a quotation or sounds sarcastic, mark it Mixed and write "quoted" or "possible sarcasm" in the note. Do not guess.
- **Word forms.** Count different forms separately ("fail", "failed", "failure") unless the user asks to group them.
- **No outside facts.** Use only the text the user gave. Do not add news, history or opinions.
- **Language.** Work in the language of the text. If the text is in a language you cannot read reliably, say so instead of guessing.

## Output format

Return the table first, then the tally.

| Word | Tone | Count | Sentence | Note |
|---|---|---|---|---|

**Tally:** Positive: n | Negative: n | Mixed: n (these are numbers of word occurrences, not a verdict on the text)

End with one line about the limits, for example: "Tone in politics depends on context and viewpoint. This list is a starting point for reading the text, not a final judgement."

## Example queries

- Find the positive and negative words in this speech: [paste text]
- Which negative words does this party manifesto use? Negative Words Only.
- Show the loaded words in this news report with counts.
- List positive and negative words in this debate transcript. Include Mixed Words off.

## Example run

**Input:** "The minister's bold plan will protect farmers, but the opposition calls it a failure and a fraud."

| Word | Tone | Count | Sentence | Note |
|---|---|---|---|---|
| bold | Positive | 1 | The minister's bold plan will protect farmers, but the opposition calls it a failure and a fraud. | |
| protect | Positive | 1 | (same sentence) | |
| failure | Negative | 1 | (same sentence) | |
| fraud | Negative | 1 | (same sentence) | |

**Tally:** Positive: 2 | Negative: 2 | Mixed: 0

Tone in politics depends on context and viewpoint. This list is a starting point for reading the text, not a final judgement.

## Limitations

- Whether a word is positive or negative in politics often depends on who is speaking. The skill marks these words Mixed instead of choosing a side.
- The skill relies on the LLM's reading of tone. It is not a trained sentiment model, so results can differ between runs and between LLMs.
- Very short texts give very little to count.
- The skill does not detect tone that is carried by facts alone, with no loaded words.

## Credits

Author: Chandan Upadhyay, M.A. in Digital Humanities and Social Sciences, IIT (ISM) Dhanbad.
The structure (six modules in sequence, six switches, verification before output) is adapted from Diptashree Banerjee's Performing Arts Book Finder skill: https://github.com/DiptashreeBanerjee/Performing_Arts_Library_Skill
AI assistance: the idea is the author's. The skill file was prepared with the help of Claude, an AI assistant.
