# QuizMaker

A React app that turns lecture notes into quiz questions. Upload a Word file, and the app reads the text in the browser and asks an OpenAI model to write questions from it. The interface is in Turkish.

An early project from December 2024. The code is kept as it was.

## Run it

You need Node.js and your own [OpenAI API key](https://platform.openai.com/api-keys). The `public` folder was deleted later, so bring it back from the history first:

```bash
git clone https://github.com/yenicibaha/quiz-maker.git
cd quiz-maker
git checkout d6c4abc~1 -- public
npm install
npm start
```

Put your key in `OPENAI_API_KEY` at the top of `src/App.js`, open http://localhost:3000 and choose a `.docx` file. The key becomes part of the page, so run it only on your own computer and never commit the key.

## How it works

1. [mammoth](https://github.com/mwilliamson/mammoth.js) extracts the text from the `.docx` file in the browser.
2. The text is sent to the OpenAI chat completions API.
3. The answer is split into lines and shown as a list.

## Limits

- Only `.docx` files are supported.
- Turkish letters are removed from the text before it is sent.
- Questions are shown as plain text. There is no answer checking or score.
- The model name (`gpt-4`) is set in `src/App.js`.
