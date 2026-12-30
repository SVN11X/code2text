[Lee esta página en español](README.md)

# Code2Text

A web page that joins a project or several documents into one text file, ready to hand to an AI.

**[Open Code2Text](https://svn11x.github.io/code2text/)**

![The Code2Text page, in Spanish, with the area to drop a ZIP or documents and the button to select files.](docs/images/capture-home.en.svg)

## The idea in one minute

You want an AI to review your project. It has hundreds of files, with code, Word documents and spreadsheets, and copying them one by one is not practical.

With Code2Text:

1. **📦 Choose.** Drop a ZIP or several documents.
2. **👀 Review.** Look at the list of what it found.
3. **💾 Save.** Press **Procesar y guardar** (process and save) and pick where.
4. **🤖 Hand over.** Upload that text file to your AI assistant.

In the normal mode, your files do not leave your computer.

## Words you will find

| Word | What it means |
| --- | --- |
| ZIP | A package that holds many files in one. |
| OCR | Reading the letters that are inside an image. |
| Local server | A program that shows the page from your own computer. |
| Docker | A program that runs another one inside an isolated box. |

## Quick start

To use it, [open the page](https://svn11x.github.io/code2text/). The page is in Spanish. It works best in Microsoft Edge or Google Chrome on a desktop. At the end you have a `.txt` file that starts with the list of all the files.

To try changes on your computer you need [Git](https://git-scm.com/downloads) and [Python](https://www.python.org/downloads/). Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/code2text
cd code2text
python -m http.server 8080
```

Open `http://localhost:8080` in the browser.

## One step further: what happens inside

![You choose a ZIP, the browser reads its files one by one and writes everything into a single text file.](docs/images/how-it-works.en.svg)

The browser reads the ZIP one file at a time and writes the result to your disk as it goes. That way it can handle large packages. The tools that read Word, Excel and PDF are downloaded from the internet when the page opens.

Some things are left out. It does not open a ZIP with a password, or the ZIP files that come inside another one. What it cannot read is noted as skipped, if you keep that option checked.

For scanned PDFs and images there is an optional add-on that runs with Docker. It is called Docling. When you use it, those files are sent to the address you type.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See the formats, the limits and the format of the result | [Reference](docs/reference.md#formatos) |
| Turn on OCR with Docling | [Reference](docs/reference.md#backend-docling-opcional) |
| Know which libraries it uses | [Third party notices](THIRD_PARTY_NOTICES.md) |
| See the changes | [Changelog](CHANGELOG.md) |

## Contributing

Propose a change with a pull request on GitHub. The [validation](docs/reference.md#validaci%C3%B3n) runs with a single command.

## License

No license was chosen yet, so the rights to the code stay with its author.
