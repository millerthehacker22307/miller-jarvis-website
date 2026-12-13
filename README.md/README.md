# Miller's Jarvis — Official Website

The official website for Miller's Jarvis, the local personal AI assistant — explaining what it is, what it can do and how to get it, and letting visitors try it in the browser with no download.

Live: https://miller-jarvis-website.vercel.app

## The Problem

A local AI assistant is hard to explain in a few words: people need to know what it does, why running it locally matters, and how to install it — and they want to try it before committing to a download and setup. A code repository alone does not answer those questions for a non-technical visitor.

## Why I Built It

I built this website as the front door for Miller's Jarvis: a clear, simple page that shows what Jarvis can do, why it runs locally, and how to get it — plus a version that runs in the browser so anyone can try talking to Jarvis first.

## How It Works

The site has two pages. `index.html` is the landing page: it introduces Jarvis as a personal AI assistant built for a laptop, shows its features (memory, a task scheduler and tools, plus English, Hindi and Hinglish), explains that it runs fully offline on a laptop CPU with no cloud and no tokens, and links to the GitHub repository and the download. `jarvis.html` is "Run Miller's Jarvis — No Download, Runs In Your Browser": a compact local AI model loads once into the browser, after which the visitor can chat with Jarvis, use its memory and scheduled tasks, and use its calculator, clock, notes and web-reading tools. A "Turbo mode" toggle speeds up replies, and example prompts help a first-time visitor get started. No account or download is needed to try it.

## Technologies Used

- HTML and CSS, with Tailwind CSS via CDN
- Vanilla JavaScript
- A compact local AI model that runs in the browser for the `jarvis.html` demo
- No build step and no backend
- Vercel for hosting

## Architecture

The site is a static website with two pages and no server code: `index.html` is the landing page and `jarvis.html` is the in-browser Jarvis demo. Styling is Tailwind CSS loaded from a CDN, and the demo page loads a compact local model into the browser on first use. Because there is no build step, the files in the repository are exactly the files that are deployed. The full local assistant itself lives in a separate repository, `miller-jarvis`.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel. To install the full local assistant, follow the instructions in the `miller-jarvis` repository.

## Limitations

- The in-browser demo is a compact model, so it is less capable than the full local assistant and needs the model to download once on first use.
- The website itself does not run the full assistant; for persistent memory, scheduled tasks and the desktop app, the `miller-jarvis` repository is needed.
- There are no accounts, so nothing from a demo session is saved between visits.

## What I'd Improve Next

- Add a comparison of the in-browser demo and the full local assistant.
- Add installation guides for Windows, macOS and Linux on the site itself.
- Add a FAQ answering common questions about local AI, privacy and hardware needs.
- Add screenshots and a short video of Jarvis in use.

## Engineering Decisions

- **A static two-page site over a framework:** a landing page and a demo need no server, so plain HTML/CSS/JS with a Tailwind CDN keeps the site fast, free to host and trivial to deploy.
- **A run-in-browser demo over a download-only pitch:** letting visitors talk to Jarvis with no download removes the biggest barrier to trying it, at the cost of a smaller model than the full local assistant.
- **A separate website repository over putting the site in the assistant's repository:** the site and the assistant have different audiences and release rhythms, so they live in separate repositories and the site simply links to the assistant's repository.
