# Movie Quiz

Six questions about films, one at a time, each with its own picture. At the end you see your score, and your answer next to the right one for every question.

**[Play it](https://quiz-app-using-java-script.vercel.app)**

![A quiz question](./Screenshots/one.png)

## Built with

HTML, CSS and plain JavaScript. The questions are in `questions.json` and load with XMLHttpRequest, so you can add your own by editing that file.

## Run it locally

The page loads a JSON file, so it needs a local server and won't work if you open `index.html` directly:

```bash
git clone https://github.com/MINALOTFY10/Movie-Quiz-App-JS.git
cd Movie-Quiz-App-JS
npx serve
```
