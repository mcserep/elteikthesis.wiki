## Install TexStudio

Add custom PPA to install recent version of TexStudio.

```bash
sudo add-apt-repository ppa:sunderme/texstudio
sudo apt update
sudo apt install texstudio
```

## Install required packages

```bash
sudo apt install texlive-lang-european texlive-bibtex-extra biber texlive-science texlive-font-utils
```

If you don't care about disk space, you may also install the full *texlive* package.
```bash
sudo apt install texlive-full biber
```

## How to fix errors

On error
```
! Package babel Error: Unknown option `hungarian'. Either you misspelled it
(babel)                or the language definition file hungarian.ldf was not found.
```
Install
```
sudo apt install texlive-lang-european
```

---

On error
```
! LaTeX Error: File `biblatex.sty' not found
```
Install
```
sudo apt-get install texlive-bibtex-extra biber
```

---

On error
```
! LaTeX Error: File `algorithm.sty' not found.
```
Install
```
sudo apt-get install texlive-science
```

---

On error
```
sh: 1: repstopdf: not found
system returned with code 32512
! Package pdftex.def Error: File `./images/elte_cimer_szines-eps-converted-to.pdf' not found: using draft setting.
```
Install
```
sudo apt install texlive-font-utils
```

## Credits
Guide based on description in [#12](https://github.com/mcserep/elteikthesis/issues/12) by [@schaumb](https://github.com/schaumb).