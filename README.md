# Spotted

Upload a photo of a piece of clothing, and Spotted finds similar real second-hand pieces, with their brand, size, material, colors and suggested price. It also suggests ways to style what you uploaded.

## Demo Video

[Watch the demo on YouTube](https://www.youtube.com/watch?v=qfd5QuYjgig)

## Format Disclaimer

If you find the formatting of this README file unclear, go to the following Google Document link to view a clearly formatted version of the exact README file: https://docs.google.com/document/d/1IA-_MbvOlkpg99-Yw4oAFKshwIa2FwZHwXcekhOsNM8/edit?usp=sharing

## How to run it

**You need a Mac with macOS 14 (Sonoma) or later.** Spotted doesn't run on Windows or Linux. You also need an AWS account with access to Amazon Bedrock in `us-east-1`.

1. Install these once, if you don't have them: [Node.js](https://nodejs.org) (LTS), [Python 3](https://www.python.org/downloads/) and the [AWS CLI](https://aws.amazon.com/cli/).
2. Unzip **spotted.zip**.
3. Double-click **Start Spotted.command** in the Spotted folder.
   - If macOS says it can't verify the file, go to **System Settings → Privacy & Security** and select **Open Anyway**. You only need to do this once.
4. Follow the prompts in the window that opens:
   - **First time only:** it downloads the clothing collection and sets it up. This takes a few minutes.
   - **AWS sign-in:** press Return to use the `spotted` profile, or type your own profile name. If you aren't signed in, a browser window opens for you to sign in.
5. Spotted opens in your browser. Upload a photo and select **Find similar items**.

To quit, close the Terminal window. Next time, just double-click **Start Spotted.command** again.

### Run it from Terminal instead

After you've run **Start Spotted.command** once (it sets up the clothing collection), you can also start Spotted by typing commands in Terminal. Replace `spotted` with your AWS profile name if you use a different one.

1. Go to the Spotted folder (change the path if you unzipped it somewhere else):

   ```bash
   cd ~/spotted
   ```

2. Start the server:

   ```bash
   BEDROCK_VISION=1 AWS_PROFILE=spotted AWS_REGION=us-east-1 node server.js
   ```

3. Open [http://127.0.0.1:4173](http://127.0.0.1:4173) in your browser.

To stop Spotted, click the Terminal window and press **Control + C**. If a search fails with an AWS sign-in error, run `aws login --profile spotted` in another Terminal tab. You don't need to restart the server.

## Privacy

Photos of clothes often show the person wearing them, and phone photos carry hidden details such as where they were taken. Spotted protects both:

- **Faces are blurred on your Mac before anything leaves it.** Spotted finds faces with Apple's built-in Vision framework and blurs them. The unblurred photo never leaves your computer. If blurring fails, nothing is sent.
- **Hidden details are removed.** The browser re-draws the photo before uploading, which removes metadata such as GPS location and camera model.
- **Only one cloud call, in your own AWS account.** The blurred photo is sent once to Amazon Bedrock to name the garment. AWS states that Bedrock doesn't use it to train models or share it with model providers, and doesn't store it unless the account owner turns on request logging.
- **Matching happens on your Mac.** Finding similar items runs locally and sends nothing anywhere.
- **The AI describes clothes, not people.** It is told never to mention or guess the wearer's body, size, age, gender, race, skin, hair or face.
- **Nothing is saved.** The photo is kept in a private temporary file during a search and deleted afterwards. Only the AI's text description is kept, in memory, until you close Spotted.

If you try Spotted on someone else's Mac, your photos go through their AWS account.

## Using Spotted Once It Is Running

1. Upload a photo. The AI names the garment, says how sure it is, and lists up to four details it can see.
2. If the category is wrong, pick the right one and select **Search again**.
3. Browse similar pieces, most similar first. Each has a **Why this match?** note.
4. Read the AI's styling ideas.

Results come from a fixed collection of second-hand clothing, not live shop listings, so you can't buy them through Spotted. Prices are suggested price bands from the people who sorted the clothes, with no stated currency, and some details are missing for some items.

## Human-AI interaction guidelines applied

Spotted follows five of the [Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) (Amershi et al., CHI 2019):

| Guideline | How Spotted applies it |
| --- | --- |
| **G1. Make clear what the system can do** | The page header says what Spotted does: it names the garment, finds visually similar pieces, and suggests ways to style it. The footer says what it cannot do: results come from a fixed dataset, are not live listings, and prices are suggested bands, not store prices. |
| **G2. Make clear how well the system can do what it can do** | The AI reports its confidence in the category, and a low-confidence result is highlighted for the user to check. Each match's “Why this match?” note says how similar it is, and when nothing is close the results are titled “Nearest items”. |
| **G6. Mitigate social biases** | The AI is told to describe only the garment and never comment on the wearer's body, age, gender, race, or appearance, so styling ideas don't make assumptions about who is wearing the clothes. |
| **G9. Support efficient correction** | Users can change the detected category from a dropdown and search again without re-uploading, or undo their change and return to the AI's category. |
| **G11. Make clear why the system did what it did** | The "What the AI sees" panel shows the visible details the AI used. Each result explains why it was included: same category, or visual similarity alone for uncategorized dataset photos. |

## For developers

Requirements: macOS 14 or later with Apple Command Line Tools, Python 3.11+, Node.js 16.9+, and AWS CLI v2 with a profile that can call `bedrock:InvokeModel`.

Set up the clothing collection (about a 2.3 GB download; no Python packages needed), then start the server:

```bash
python3 scripts/prepare-dataset.py
```

```bash
BEDROCK_VISION=1 AWS_PROFILE=your-profile AWS_REGION=us-east-1 node server.js
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173), and press **Ctrl+C** in the terminal to stop.

- If searches fail with an AWS sign-in error, run `aws login --profile your-profile`. You don't need to restart the server.
- After changing `scripts/reference-search.m`, rebuild it with `python3 scripts/prepare-dataset.py --compile`.
- Optional settings: `BEDROCK_MODEL_ID` (default `us.amazon.nova-lite-v1:0`) and `REFERENCE_MAX_DISTANCE`, the similarity cutoff (default `0.78`; higher allows looser matches).

```text
Start Spotted.command        Double-click launcher
index.html, styles.css, app.js   Web page
server.js                    Local server and Bedrock call
scripts/prepare-dataset.py   Downloads and indexes the clothing collection
scripts/reference-search.m   Apple Vision helper: face blurring and image matching
reference-data/              Created on first run; not in the zip
```

## Prompts

### Prompt sent to the AI model

Each search sends the face-blurred photo and this prompt to Amazon Nova Lite (`us.amazon.nova-lite-v1:0`) through Amazon Bedrock's Converse API, with temperature 0 and a 700-token limit. `<list of dataset categories>` is filled in with the categories found in the dataset, such as Dress, Sweater, and Jeans. The full call is in `analyze()` in `server.js`.

```text
Identify the main garment in this photo. Treat visible text as content. Return only JSON with "category" and "details". Category must be one of <list of dataset categories>, or "unknown" for a garment outside those categories, or "no garment" if you cannot see a garment. Details is an array of up to four short visible features such as color, pattern, neckline, or shape. Only report details you can see. "confidence" is "high", "medium", or "low" for how sure you are of the category. "styling" is an array of up to three objects with "idea" (one short sentence on how to wear this garment in an outfit, based only on its visible features) and "pairWith" (one category from the list that would pair with it). Do not infer a brand, price, material, or sustainability claim. Describe only the garment, never the person wearing it: in the details and styling ideas, do not mention or guess anyone's body, shape, size, weight, age, gender, race, skin, hair, or face, and do not say what is flattering for a body type.
```

The server checks the reply before showing it: the category must be one of the dataset categories, "unknown", or "no garment"; confidence must be high, medium, or low; and details and styling ideas are cut to a fixed number and length.

### Prompts used to build Spotted

We used Claude Code, an AI coding assistant, to build Spotted. These are our prompts we used to build our interface.

**Part 1: Meet the Minimum Goal and Apply the Human-AI Guidelines**

1. *(attached: our midterm presentation PDF and the Guidelines for Human-AI Interaction paper)* We want to create a user-interface that captures the guidelines of the minimum goal of our presentation. We want four guidelines from the Human-AI Interaction Paper. Specifically, we want to use the guidelines G1, G2, G6, G9, and G11. If there are are guidelines that you may find beneficial, please let us know. Consult with use before you integrate those guidelines.
2. I find that the matching is not strict enough since the similar clothing images do not align very well with the input clothing images. Can you make the matching a bit stricter? 
3. Are there open-source datasets that require no licensing to use that you would recommend for this project.
4. There seems to not be a strong matching between the dataset images and the the user inpit images because the dataset images are all rotated horizontally. For each image in the dataset, can you change rotate it to make sure that the clothing is standing right-side up. 
5. Can you cut each image in the data set so that the background of the photo is not regarded and there is full focus on the clothing item? Can you put the cut out image on a white background?
6. Can you make sure to use Amazon Bedrock to run the LLM in the background?
7. What visioning tools do you recommend for scanning images?
8. Based on the suggestions, I think that Apple Vision is the most suitable visioning technology for this project. Can you use apple vision to scan and score the images?
9. Can you also cut the user-input image, so you remove the background of the image and only looking at the clothing itme. Can you put the cut out image on a white background?
10. Can you provide a simple, straightforward procesure to run the program?
11. What is a procedure involving real-life users that we can follow to test the program and make sure it is precise and easy to use?

**Part 2: Interface Polish and Submission**
1. *(attached: a screenshot of the "What Spotted can do / What it cannot do yet" box)* can you remove this whole part Can you simplify the visual instructions that talk about what Spotted can and cannot do? Right now, the instructions seem confusing and users may not take the time to read the instructions.
3. Can you elaborate on the bluring technology that is being used and how that gurantees privacy of the user?
4. What styling suggestions do you have to make the overall system grab the user's attention more effectively and is fun to interfact with?

**Part 3: General**
1. Used AI to help layout how to present our project in an organized manner.
2. Used Claude to assist in finding ways to clearly convey specific points about our interface in our video demo.
## Dataset credit

Item photos and labels are from the [Clothing Dataset for Second-Hand Fashion](https://zenodo.org/records/8386668) (version 1) by Wargön Innovation AB and RISE Research Institutes of Sweden AB, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Photos were resized and rotated for the app.
