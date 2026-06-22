# Prompt Engineering Final Assessment

A self contained, browser based exam for a corporate Prompt Engineering training course. It is a single HTML page with no build step, no dependencies, and no server. You open the file and it works.

The exam covers prompt anatomy, prompting techniques such as zero shot, one shot, and few shot, tool selection, and responsible use of AI at work. It is worth 100 points across three sections and includes a sixty minute timer.

## Features

* Bilingual interface in English and Persian. A single button switches the whole exam between the two languages, including a full right to left layout and a dedicated Persian display font.
* Light and dark themes, switchable at any time.
* Three sections that total 100 points: ten multiple choice questions (30), two written questions (30), and two practical tasks (40).
* Automatic scoring for the multiple choice section. The candidate selects Finish and score and sees the result for that section instantly.
* A sixty minute timer, live word counters on the written answers, and an Export button that saves every answer to a plain text file.
* A separate instructor copy that reveals the answer key and grading rubrics and provides a live grading console. The console reads the multiple choice score automatically and adds the points you enter for the written and practical sections to produce a total out of 100.
* No tracking, no external services, and no internet connection required after the page loads. The only outbound request is for the web fonts, and the page still works without them.

## Files

* `index.html` is the exam that candidates complete. This is the public facing page.
* `instructor.html` is the instructor copy. It shows the correct answers, the rubrics, and the grading console. Treat it as confidential. See the security note below.
* `README.md` is this document.
* `LICENSE` is the license for the project.

## Run it locally

Open `index.html` in any modern browser. There is nothing to install and no command to run.

## Deploy on GitHub Pages and get a public link

You can publish the exam in a few minutes and receive a public web address that anyone can open. Pick one of the two methods below.

### Method A. From the GitHub website, no command line

1. Sign in to GitHub and click New to create a repository. Give it a name, for example `prompt-engineering-exam`, set it to Public, and click Create repository.
2. On the new repository page, click the link that says uploading an existing file.
3. Drag `index.html`, `README.md`, and `LICENSE` into the upload area. Leave `instructor.html` out if you do not want the answers to be public. Click Commit changes.
4. Open the Settings tab of the repository.
5. In the left menu, click Pages.
6. Under Build and deployment, set Source to Deploy from a branch. Choose the `main` branch and the `/ (root)` folder, then click Save.
7. Wait about one minute and refresh the Pages screen. GitHub shows the live address near the top.

### Method B. From Git on your computer

1. Create a Public repository on GitHub as in Method A, but do not upload anything yet.
2. In a terminal, move to the folder that contains `index.html` and run:

   ```bash
   git init
   git add index.html README.md LICENSE
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/your-username/prompt-engineering-exam.git
   git push -u origin main
   ```

3. Open the repository Settings, then Pages. Set Source to Deploy from a branch, choose the `main` branch and the root folder, and click Save.

### Your public link

Once Pages finishes building, the exam is available at an address in this shape:

   ```
   https://your-username.github.io/repository-name/
   ```

For example, if your username is `sara` and the repository is `prompt-engineering-exam`, the link is:

   ```
   https://sara.github.io/prompt-engineering-exam/
   ```

Because the file is named `index.html`, it loads automatically, so the candidate never has to type a file name. Share that link with your candidates.

Two optional notes. If you want the exam at the top level address `https://your-username.github.io`, name the repository `your-username.github.io` instead. And remember to leave `instructor.html` out of any public repository if you do not want the answers reachable.


## Security note on the instructor copy

`instructor.html` contains the correct answers and the rubrics. If you deploy the whole repository publicly, anyone can open that file directly. Choose one of these approaches:

* Keep `instructor.html` out of the public repository and store it somewhere private.
* Or keep the candidate exam in a public repository and the instructor copy in a separate private repository.

The automatic scoring in `index.html` needs the answer key for the multiple choice section, so that key is included in the page in an encoded form. Someone who reads the page source could recover it. For a supervised exam this is acceptable. For a high stakes exam, remove the automatic scoring from the candidate page and score every submission from the instructor copy instead.

## How candidates submit their work

Answers live in the page memory only and are cleared if the page is refreshed, so candidates should use the Export button when they finish. Export saves a text file that contains their name, their multiple choice answers, the automatic score for the multiple choice section, and their written and practical responses. They send that file to you, or you collect it at the end of the session.

The two practical tasks ask candidates to write a real working prompt and to build an audio overview and a slide set in NotebookLM, then paste the shareable links into the form. Those links are captured in the same export.

## Customizing

The questions, options, rubrics, and labels are written directly in the markup of each HTML file, including both the English and Persian text. To change a question, search for its text and edit it in place. The color palette is defined with CSS variables near the top of each file, so you can adjust the look in one location. The timer length is set in the script at the bottom of each file.

## Browser support

Tested behavior relies only on standard HTML, CSS, and JavaScript. Any current version of Chrome, Edge, Firefox, or Safari will run it.

## License

Released under the MIT License. See the `LICENSE` file for the full text.
