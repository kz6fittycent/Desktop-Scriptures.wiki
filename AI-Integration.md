# AI Integration

AI-assisted search lets you ask a question in your own words - e.g. "how did Christ organize the Nephite church" - and get pointed at real, matching scripture, with the option to refine the results conversationally ("no, just the ones about baptism").

It's entirely opt-in and bring-your-own-endpoint: nothing is sent anywhere until you enable it and provide your own AI endpoint below. The app never trusts AI-generated text as content - every result is a real verse from Desktop Scriptures' own database, resolved and validated before it's shown. The model is never given room to explain or discuss doctrine; it only ever proposes references, and only real ones ever reach the screen.

## Setting it up

Open **AI Integration → AI Settings...** from the menu bar.

![AI Settings dialog - enable checkbox, base URL, API key, model, and a Test Connection button](images/ai-settings-dialog.png)

Fill in:

- **Enable AI-assisted search** - the master opt-in switch. Leave this unchecked and nothing here ever does anything.
- **Base URL** - your AI provider's API endpoint. Defaults to OpenAI's (`https://api.openai.com/v1`), but any OpenAI-compatible endpoint works - a locally-run server (e.g. [LM Studio](https://lmstudio.ai/), [Ollama](https://ollama.com/) with its OpenAI-compatible endpoint, [llama.cpp](https://github.com/ggml-org/llama.cpp) server) or another hosted provider.
- **API Key** - your key for that endpoint. Optional - leave it blank if you're pointing at a local server that doesn't require one.
- **Model** - the model name your endpoint expects (e.g. `gpt-4o-mini`).

Click **Test Connection** to confirm the app can actually reach your endpoint before saving. Click **OK** to save.

## Using it

Once enabled, just type a full question into the search bar (in your own words, not keywords) and press Enter. Matching scripture appears under "Suggested by AI," and any General Conference talks or Liahona articles already known to cite a suggested verse are shown right below it, each labeled by source. A local keyword search still runs alongside it, so you get both.

![AI-assisted search answering a natural-language question, then narrowed with a follow-up](images/ai-search.png)

Use the follow-up box at the bottom to refine the results without starting a new search - "just the ones about baptism," "only from the Book of Mormon," and so on. Each follow-up appends to the same conversation thread.

## Troubleshooting

- **"AI search failed"** - usually a network or endpoint problem. Check the Base URL and that your local server (if you're using one) is actually running.
- **An authentication warning** - your endpoint rejected the request, most likely over the API key. Add one (or double check it), or leave it blank if your server doesn't need one.
- **No matches found** - the model didn't recognize a real, resolvable reference in its answer. The raw response is shown for diagnostic purposes so you can see what it actually said.

## Pages

- **[[Installation]]** - installing the Snap, first launch
- **[[AI Integration]]** - connecting your own AI endpoint for AI-assisted search
- **[[Sync]]** - keeping your notes, tags, and highlights in sync across devices
- **[[Landing Page Extras]]** - Church News, Come Follow Me, and Inspirational Message
- **[[Journal]]** - one searchable entry per day, optionally linked to a passage
- **[[Listen]]** - have any chapter read aloud, verse by verse, in a choice of 4 offline voices
- **[[General Conference Reminder]]** - an opt-in heads-up before Conference starts
- **[[Temple Recommend Reminder]]** - an opt-in, offline heads-up before your recommend expires
- **[[Family History Reminder]]** - an opt-in nudge at random, spaced-out intervals
