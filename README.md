# QnA-Guruji

Paste some text, ask a question about it, and get the answer from the text. The language model runs inside your browser, so what you type is not sent to a server.

**[Try it](https://qna-guruji.vercel.app/)**. The first visit takes a moment while the model downloads.

![A passage about Nikola Tesla, the question "What did Tesla experiment with?", and the answers found in the passage](image-1.png)

## How it works

1. On load, the app downloads a MobileBERT model that was trained to find answers in a passage.
2. TensorFlow.js runs it on your graphics card through WebGL.
3. The model points to the parts of your text most likely to answer the question, and the app lists them.

It finds answers and does not write them. If the passage does not contain the answer, it cannot help.

Built with React 18, [TensorFlow.js](https://www.tensorflow.org/js) and its [question answering model](https://github.com/tensorflow/tfjs-models/tree/master/qna). The part worth reading is [`src/components/Body.js`](src/components/Body.js).

## Run it

```bash
git clone https://github.com/Debraj550/QnA-Guruji.git
cd QnA-Guruji
npm install
npm start
```

Then open http://localhost:3000.

## Limits

- It needs a browser with WebGL.
- Answers that overlap are all listed, so the same one can appear more than once.
- It works best in English, and with facts that are stated directly in the text.

I built this in September 2023 to learn how to run a language model without a backend.
