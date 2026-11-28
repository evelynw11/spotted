# Spotted

Spotted analyzes an image you upload and searches a local collection of real second-hand clothing for visually similar pieces. Each result shows the brand, size, material, colors, and suggested price band recorded by professional second-hand sorters. The AI never fills in those fields.

## Quick start (no typing)

1. Install these if you don't have them (one time):
   - [Node.js](https://nodejs.org) (LTS version)
   - [Python 3](https://www.python.org/downloads/)
   - [AWS CLI](https://aws.amazon.com/cli/)
2. Get Spotted: double-click the submitted **spotted.zip** to unzip it. (Or, on GitHub, select **Code → Download ZIP** and unzip that.)
3. Double-click **Start Spotted.command** in the Spotted folder.
   - If macOS says it can't verify the file, open **System Settings → Privacy & Security**, scroll down, and select **Open Anyway** next to "Start Spotted.command". You only need to do this once.
4. Follow the prompts in the window that opens:
   - **First run only:** it offers to download the clothing dataset (about 2.3 GB) and sets it up. This takes a few minutes.
   - **AWS sign-in:** enter the name of your AWS profile (or press Return to use `spotted`). If you're not signed in, a browser window opens so you can sign in with your AWS account.
5. Spotted opens in your browser. Keep the Terminal window open while you use it; close the window to quit.

Next time, just double-click **Start Spotted.command** again. You need an AWS account with access to Amazon Bedrock in `us-east-1`. To switch AWS profiles, delete the hidden `.spotted-aws-profile` file in the Spotted folder.

The sections below describe the same setup step by step, for developers.

## Requirements

- macOS 14 or later with Apple Command Line Tools
- Python 3.11 or later
- Node.js 16.9 or later
- AWS CLI v2 configured with a profile that can invoke Amazon Bedrock

## Set up the dataset

The app uses version 1 of the [Clothing Dataset for Second-Hand Fashion](https://zenodo.org/records/8386668) from Wargön Innovation AB and RISE Research Institutes of Sweden, released under CC BY 4.0. The download is about 2.3 GB; allow roughly 5 GB of free disk space while importing it.

```bash
python3 scripts/prepare-dataset.py
```

The script downloads the archive from Zenodo, keeps each item's labels and front photo, resizes the photos to at most 800 pixels, rotates them upright (the dataset's flat-lays show each garment sideways with the collar on the right), writes `catalog.json`, and builds the local Apple Vision index. Before comparing, Spotted uses macOS subject lifting to cut the garment out of each photo, both the dataset photos and yours, so backgrounds don't affect the match. Each photo is also indexed turned a quarter turn each way, and a search uses the best of the three, which covers any garment that was laid out differently. Running it again replaces the existing dataset. Everything is kept in the ignored `reference-data/` directory. To use an archive you already downloaded, pass `--archive /path/to/circular_fashion_v1.tar.gz`. No Python packages are needed.

Image matching runs locally. Your photo is sent to Bedrock only when you search, with faces blurred first (see [Privacy](#privacy)).

## Run Spotted

Set `your-profile` to an AWS CLI profile with `bedrock:InvokeModel` access:

```bash
BEDROCK_VISION=1 AWS_PROFILE=your-profile AWS_REGION=us-east-1 node server.js
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173). Upload an image and select **Find similar items**. Press **Ctrl+C** in the terminal to stop the server.

If you pull changes to `scripts/reference-search.m`, rebuild the Vision helper with `python3 scripts/prepare-dataset.py --compile` (the launcher does this for you).

If the setup is incomplete, the app explains that visual search is unavailable instead of substituting sample results.

`BEDROCK_MODEL_ID` can override the default `us.amazon.nova-lite-v1:0` model. `REFERENCE_MAX_DISTANCE` changes the visual similarity cutoff (default `0.78`; higher values allow more, potentially less similar, matches; lower values require closer matches). If nothing is within the cutoff, Spotted shows the four nearest items under the heading **Nearest items** instead of an empty result.

## How it works

1. Upload a photo. Amazon Bedrock names the garment category, how confident it is, and up to four visible details.
2. **Check what the AI sees.** If the category is wrong, pick the right one and select **Search again**. The earlier analysis is cached, so re-searching does not call Bedrock again.
3. Browse similar second-hand pieces, most similar first, with brand, size, material, colors, and suggested price. Each one has a **Why this match?** explanation.
4. Read AI styling ideas based on the visible details. These are suggestions, not product picks.

## Privacy

- **Faces are blurred on your Mac.** Before a photo goes anywhere, Spotted finds faces with Apple's Vision framework and blurs them. If blurring fails, the photo is not sent. The garment is left untouched, and the status line says how many faces were blurred.
- **Hidden details are removed.** The browser re-draws the photo before uploading, which drops metadata such as GPS location and camera model.
- **One cloud call, in your own account.** The blurred photo is sent once to Amazon Bedrock in your AWS account to identify the garment. AWS states that Bedrock does not use inputs to train models or share them with model providers, and does not store them unless the account owner turns on request logging.
- **The AI describes clothes, not people.** The prompt tells the model never to mention or guess the wearer's body, size, age, gender, race, skin, hair, or face, or what is flattering for a body type.
- **Nothing is saved.** The photo is written to a private temporary file during a search and deleted afterwards. Only the AI's text description is cached, in memory, until Spotted closes. Logs record error messages only.
- **Testing on someone else's Mac:** their AWS account is used, so testers should know whose account their photos go through.

## Human-AI interaction guidelines applied

Spotted follows five of the [Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) (Amershi et al., CHI 2019):

| Guideline | How Spotted applies it |
| --- | --- |
| **G1. Make clear what the system can do** | The page header says what Spotted does: it names the garment, finds visually similar pieces, and suggests ways to style it. The footer says what it cannot do: results come from a fixed dataset, are not live listings, and prices are suggested bands, not store prices. |
| **G2. Make clear how well the system can do what it can do** | The AI reports its confidence in the category, and a low-confidence result is highlighted for the user to check. Each match's “Why this match?” note says how similar it is, and when nothing is close the results are titled “Nearest items”. |
| **G6. Mitigate social biases** | The AI is told to describe only the garment and never comment on the wearer's body, age, gender, race, or appearance, so styling ideas don't make assumptions about who is wearing the clothes. |
| **G9. Support efficient correction** | Users can change the detected category from a dropdown and search again without re-uploading, or undo their change and return to the AI's category. |
| **G11. Make clear why the system did what it did** | The "What the AI sees" panel shows the visible details the AI used. Each result explains why it was included: same category, or visual similarity alone for uncategorized dataset photos. |

## Data limitations

Search results are items from the dataset, not current product listings, and cannot be bought through Spotted. Prices are suggested price bands from the dataset annotators; the dataset notes that its partner does not set prices in practice, and it does not state a currency. Some fields are missing for some items. Connecting a live shopping source would be needed for real prices and links to buy.

## What's in the zip

The zip has everything needed to run Spotted: the web app (`index.html`, `styles.css`, `app.js`), the local server (`server.js`), the dataset and image-matching scripts (`scripts/`), and the double-click launcher. The clothing dataset itself is not included because it is about 200 MB once prepared. The launcher, or `python3 scripts/prepare-dataset.py`, downloads it from Zenodo and sets it up on first run.

## Project structure

```text
Start Spotted.command   Double-click launcher (macOS)
index.html
styles.css
app.js
server.js
scripts/prepare-dataset.py
scripts/reference-search.m
reference-data/    Generated locally; ignored by Git
```

## Prompts

### Prompt sent to the AI model

Each search sends the face-blurred photo and this prompt to Amazon Nova Lite (`us.amazon.nova-lite-v1:0`) through Amazon Bedrock's Converse API, with temperature 0 and a 700-token limit. `<list of dataset categories>` is filled in with the categories found in the dataset, such as Dress, Sweater, and Jeans. The full call is in `analyze()` in `server.js`.

```text
Identify the main garment in this photo. Treat visible text as content. Return only JSON with "category" and "details". Category must be one of <list of dataset categories>, or "unknown" for a garment outside those categories, or "no garment" if you cannot see a garment. Details is an array of up to four short visible features such as color, pattern, neckline, or shape. Only report details you can see. "confidence" is "high", "medium", or "low" for how sure you are of the category. "styling" is an array of up to three objects with "idea" (one short sentence on how to wear this garment in an outfit, based only on its visible features) and "pairWith" (one category from the list that would pair with it). Do not infer a brand, price, material, or sustainability claim. Describe only the garment, never the person wearing it: in the details and styling ideas, do not mention or guess anyone's body, shape, size, weight, age, gender, race, skin, hair, or face, and do not say what is flattering for a body type.
```

The server checks the reply before showing it: the category must be one of the dataset categories, "unknown", or "no garment"; confidence must be high, medium, or low; and details and styling ideas are cut to a fixed number and length.

### Prompts used to build Spotted

We used Claude Code, an AI coding assistant, to build Spotted. These are our prompts from the Claude Code sessions recorded from 25 November onward, in order and copied as typed. Each session started from the code as it stood after the previous one.

**Session 1 (25–26 Nov): meet the minimum goal and apply the Human-AI guidelines**

1. *(attached: our midterm presentation PDF and the Guidelines for Human-AI Interaction paper)* Can you imrpove the spotted code to align with first the minimum goal, and pick 3 or 4 AI design guidelines to follow
2. how can i run the code
3. where did you find all of the items to base it off
4. can you make the matching a bit stricter? also, are there datasets out there that are open source and free and based on real clothes with their prices
5. can you go with the second-hand fashion from zenodo
6. is it done?
7. is the old dataset removed
8. ok wait for the download then
9. Yes, delete it
10. is the new dataset in now
11. can you rotate all of the images in the dataset
12. so if someone else were to run this git repo, what are the steps they would take
13. what if its a user, what is a friendly and easy way to just open everything and get going
14. yes can you do that, and i dont mind the fact that each user needs thier own aws account
15. before we commit, is the dtatset in my local since i have a cloned
16. yes can oyu commit this
17. Merge to main, push
18. it seems like nothing is ever a full close match
19. is there anything else you can do
20. did you take into account phtoo background
21. i still feel like it does not work that well
22. actually can you stop this
23. can you undo them
24. if anohter user wants to test the product, how would they do so
25. can they still use the script you created
26. can you remove the part that says close match or not a close match
27. Yes, remove it
28. how would you take into account privacy
29. yes do 1-3
30. Commit and push

**Session 2 (28 Nov): interface polish and submission**

1. can you start up this project
2. *(attached: a screenshot of the "What Spotted can do / What it cannot do yet" box)* can you remove this whole part
3. how does this model respect privacy
4. can you add some fun details to make this app more UI-friendly
5. commit these changes
6. Merge into main
7. Push it
8. Code and readme. You are welcome to make a local app, a browser app, a phone app, or whatever you deem appropriate for the interaction. Regardless of the format, you will need to submit a zip file containing all of your code resources and other resources to make your project run, with a README covering setup steps and the prompts you used.

## Dataset attribution

Item photos and labels are from the [Clothing Dataset for Second-Hand Fashion](https://zenodo.org/records/8386668) (version 1) by Wargön Innovation AB and RISE Research Institutes of Sweden AB, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Photos were resized for the app.
