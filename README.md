# 💼 Modern LaTeX CV Template

![Demo](demo.gif)

This project provides a **modern, professional, and clean Curriculum Vitae (CV) template** built with **LaTeX**.  
It features a stylish **two-column layout** that is easy to read and customize — perfect for job applications in **tech, academia, and other professional fields**.

The template uses the **Fira Sans** font for a modern feel and **FontAwesome icons** for contact details, ensuring a polished final PDF.

---

## ✨ Key Features

- **Two-Column Layout:** Visually separates contact info, profile, and skills from work experience and education.  
- **Professional Typography:** Uses the `Fira Sans` font and `microtype` package for a clean, modern aesthetic and improved readability.  
- **Easy to Customize:** All personal information is defined in one section using simple LaTeX commands, so you can update details without touching layout code.  
- **Iconography:** Integrates **FontAwesome** (for GitHub) and **Marvosym** icons for contact details.  
- **Minimalist Design:** Clean and uncluttered to focus the recruiter’s attention on your content.  
- **Zero Margins:** Uses the entire A4 page, with colored and white columns creating a modern, borderless look.

---

## 🧰 Prerequisites

- A full **LaTeX distribution**, such as **TeX Live**, **MiKTeX**, or **MacTeX**.  
- The **Fira Sans** font installed (most distributions include it automatically, or you can find it on Google Fonts).  
- The **fontawesome** LaTeX package (install via your LaTeX distribution’s package manager if missing).

---

## 🚀 How to Use

Getting your CV ready is a simple **two-step process**.

### 1. Fill in Your Information

Open the `main.tex` file.  
All the content you need to change is in **Section 3 (USER-DEFINED CONTENT)**.

Update the following commands with your personal details:

```latex
% --- Main Info ---
\newcommand{\myName}{[Your Name]}
% \newcommand{\myPhoto}{path/to/your/photo.png} % Uncomment to add a photo
\newcommand{\myEmail}{your.email@example.com}
\newcommand{\myPhone}{+[Country Code] [Your Number]}
\newcommand{\myWebsite}{yourwebsite.com}
\newcommand{\myGithub}{your-username} % Add your GitHub username here
\newcommand{\myLocationOne}{[City, State]}

% --- Left Column Content ---
\newcommand{\myProfile}{%
    Your professional summary goes here.
}
\newcommand{\mySkills}{%
    \begin{itemize}[label={\small\faAngleRight}]
        \item Skill one...
        \item Skill two...
    \end{itemize}
}
\newcommand{\myLanguages}{%
    Language One: Native \\
    Language Two: Fluent
}
```

### 2. Choose Your Color Theme

In `main.tex`, go to the "SMART THEME SELECTOR" section near the top. Change the color inside `\settheme{...}` to choose your theme.

```latex
% [TODO] CHOOSE YOUR THEME HERE by calling \settheme
\settheme{cvblue}
% \settheme{cvorange}
% \settheme{cvlightgrey}
```
Available themes are: `cvblue`, `cvorange`, and `cvlightgrey`.

### 3. Add Your Experience and Education

In the right column of the document body (**Section 4**), use the `\cvline` command to add entries for your education and experience.  
The command takes **three arguments**:

```latex
\cvline{Title/Degree}{Institution/Company}{Date Range}
```

Use the `\smaller{}` command to add bullet points with descriptions for each role.

#### Example

```latex
\headright{Experience}
\cvline{Software Engineer}{Example Corp, New York, NY}{Oct. 2024 -- Present}
\smaller{Developed a new feature that increased user engagement by 15%.}
\smaller{Technologies used: Go, React, PostgreSQL.}
```

---

## 🧩 Compile the Document

Compile `main.tex` using your preferred LaTeX editor or command line tool:

```bash
pdflatex main.tex
```

You may need to run it **twice** to ensure all formatting and references are correct.

---

## 🎨 Customization

### Changing the Theme Color

#### Adding a New Color

To add your own color theme, follow these steps

1. Define your new color in the "COLOR DEFINITIONS" section:

    ```latex
    \definecolor{mycolor}{HTML}{123456} % Add your hex code
    ```
2. Set it as the active theme using the `\settheme` command:

    ```latex
    \settheme{mycolor}
    ```

### Adding a Photo

To add a profile photo:

1. Uncomment the `\myPhoto` command in Section 3 and provide the path to your image file.
2. Uncomment the `\includegraphics` line in the document body (left column).

```latex
% In Section 3:
\newcommand{\myPhoto}{path/to/your/photo.png}

% In Section 4 (left column):
\null\hfill\includegraphics[width=0.65\textwidth]{\myPhoto}\hfill\null
```

---

📄 **Author:** Template maintained by [fromcaio](https://github.com/fromcaio)  
🗓️ **Last Updated:** October 12, 2025