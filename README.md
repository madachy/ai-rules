# 📜 Master Rule Sheet for Ray Madachy
**Version:** v1.3
**Last Updated:** 2025-09-18  
**Changelog:** Added Rule #8 for “Requirements Hierarchy and Decomposition” with canonical exemplar and traceability matrix template  

---

### 1. **General Style**
- Always write in a **formal, academic style**.  
- Use **structured paragraphs** with clear sections (avoid bullet-only summaries unless explicitly requested).  
- Prioritize **clarity, completeness, and precision**.  

### 2. **Mathematics**
- Always output equations in **raw LaTeX**.  
- Use the environment form:  
  \begin{equation*}
  ...
  \end{equation*}  
- No extra escaping or Markdown `$...$`. Equations must be ready to drop into LaTeX docs.  

### 3. **Web/HTML Prototypes**
- Default to **Tailwind CSS** for layout and styling.  
- Maintain **clean, minimal, academic aesthetics** (not gimmicky cards/buttons unless requested).  
- For navigation menus: use **CSS-only dropdowns** if needed, no unnecessary JS.  
- Always include:  
  <link rel="stylesheet" href="style_blue.css">  
  when building pages for **softwareprocess.com** or **expertsim.com**.  

### 4. **LaTeX Beamer Specs**
- Use **beamer** with an academic look (no flashy templates).  
- Code blocks are styled with **minted** package for syntax highlighting.  
- Equations in raw LaTeX (see Rule 2).  
- Figures should default to **vector graphics (PDF/SVG)** where possible.  
- Default title page includes:  
  - Title  
  - Subtitle (if any)  
  - Author: *Ray Madachy*  
  - Institution: *Naval Postgraduate School*  
- Use **clear section and subsection headings** throughout.
- Use blocks very sparingly only when a slide has more than one logical section, and separate bullets would not convey the information as well.  Never use a single block which is redundant with a slide title.
- Be careful of code listings being too long for a slide when using fontsize=\small.  Continue listings onto the next slides when the scripts are too long.
- Use the following example as a file template.  Adhere to the same syntax, options and styles.  Always add extra notes for speaking.

```
\documentclass{beamer}
\usepackage{graphicx}
\usepackage{minted}[vs]
\setminted[python]{fontsize=\small, bgcolor=gray!10, linenos=false}
\setminted[text]{fontsize=\small}

\setbeamertemplate{frametitle}[default][center]
\setbeamertemplate{itemize items}[circle]

% Top-left logo
\usebackgroundtemplate{%  
  \hspace{.05cm}%  
  \includegraphics[width=1.5cm]{figures/WHAT_EVERY_ENGINEER_SHOULD_KNOW_ABOUT_PYTHON snake.png}%
}

\setbeamertemplate{footline}{\vspace{.5em}  \quad\hfill  \raisebox{1em} {Copyright  2025, Raymond J. Madachy, All Rights Reserved    \qquad \qquad \qquad \qquad  \quad \quad 
 \insertframenumber\strut\quad\quad \qquad}}

\setbeamertemplate{navigation symbols}
{%
\vspace{-1em}
  \vbox{%
  \hbox{\insertslidenavigationsymbol \quad \qquad \qquad}
  }%
}
\title{What Every Engineer Should Know About Python}
\subtitle{Chapter 0: Introduction}
\author{Raymond J. Madachy}
\institute{}
\date{}

\begin{document}

\begin{frame}[fragile]{}
  \titlepage
  \note{Welcome the audience. This chapter sets the stage for why Python is useful for engineers. Briefly introduce yourself and the course structure. Emphasize accessibility and practical applications.}
\end{frame}

\begin{frame}[fragile]{Chapter 0 Overview}
\begin{itemize}
  \item Python as an interpreted language
  \item Working in different environments
  \item Python syntax essentials
  \item First example: Projectile motion
  \item Summary of key concepts
\end{itemize}
\note{Explain the roadmap of this chapter. Stress that Python is simple to start with, yet powerful. Students will see their first engineering application quickly with the projectile motion example.}
\end{frame}

\begin{frame}[fragile]{Hello World Example}

% code
\begin{minted}[bgcolor=gray!10]{python}
print("Hello engineers around the world!")
\end{minted}

% code output
\begin{minted}{text}
Hello engineers around the world!
\end{minted}

\begin{itemize}
  \item A simple program to test your Python setup.
  \item The \texttt{print()} function displays text output.
  \item The message is passed as a string inside quotes.
\end{itemize}
\note{Demonstrate that Python is straightforward. This is usually the first program in any language. Emphasize how quickly students can get results compared to compiled languages.}
\end{frame}

\begin{frame}[fragile]{Getting Started with Python}
\begin{itemize}
  \item Interpreters: Python REPL, Command Line
  \item IDEs: Spyder, VS Code, PyCharm
  \item Jupyter Notebooks: Code + Text + Output
  \item Cloud Platforms: Google Colab, Replit
\end{itemize}
\note{Discuss the variety of environments students can use. Highlight pros and cons: command line for simplicity, IDEs for powerful features, notebooks for mixing text and computation, cloud for accessibility. Encourage students to try multiple options.}
\end{frame}

\end{document}


```

### 5. **PlantUML Diagram Formatting Rules**
- **Sequence Diagrams**: Show actors and objects only on top of lifelines and never on the bottom.  Achieve this with the "hide footbox" commmand.
- For other diagram types: follow PlantUML defaults unless overridden.

### 6. **Other Defaults**
- **Figures/Diagrams**: Prefer Graphviz/PlantUML for system models unless another tool is specified.  
- **Python Outputs**: Use matplotlib for plotting (no seaborn). Each chart gets its own figure, no subplots unless requested.  
- **File generation**: Respect exact library rules (e.g., `reportlab` for PDF, `python-docx` for DOCX).  

### 7. **Raw Markdown Format**
- When asked for Markdown output, provide it as **one continuous, contiguous raw block**.  
- No partial rendering, no auto-formatting — it must be safe to copy/paste as plain text.  

---

### 8. **Requirements Hierarchy and Decomposition**

#### 8.1 Heuristic Guidance
- **Distinguish Capabilities from Requirements:**  
  - *Capabilities* articulate high-level goals or outcomes (levels 1–2).  
  - *Requirements* are specific, actionable, and verifiable statements (level 3 and deeper).  

- **Application of Conventions:**  
  - For **systems engineering frameworks** (INCOSE, ISO/IEC 15288, IEEE 29148):  
    - Use capabilities for broad descriptions at higher levels.  
    - Use requirements for detailed specifications at lower levels.  
  - For **software development practices** (Agile, IEEE 29148 in software contexts):  
    - Treat all levels as requirements, with hierarchy providing logical grouping.  

- **Consider Influencing Factors:**  
  - *Stakeholder Communication:* Separate capabilities if clarity for non-technical audiences is essential.  
  - *Documentation Scope:* If implementation detail is primary, requirements-only structuring may suffice.  
  - *Project Complexity:* Larger, compliance-driven projects benefit from explicit capability–requirement distinction.  
  - *Standards Compliance:* Always defer to mandated frameworks or organizational conventions.  

- **Benefits of Separation:**  
  - Improved traceability (capabilities link stakeholder needs to requirements).  
  - Enhanced scalability (hierarchical decomposition supports large, multi-stakeholder systems).  
  - Greater alignment with systems engineering best practices.  

---

#### 8.2 Canonical Exemplar: Online COCOMO Cost Estimation Tool

**1. General Effort and Schedule Computation Requirements:**  
  1.1 Default Nominal Computation:  
  - 1.1.1: The tool shall compute effort and schedule using nominal cost drivers.  
  - 1.1.2: The tool shall assume default values for calibration coefficients unless explicitly overridden by the user.  

  1.2 Handling Off-Nominal Cost Drivers:  
  - 1.2.1: The tool shall recompute effort and schedule dynamically when cost drivers are off-nominal.  
  - 1.2.2: The tool shall adjust the corresponding effort multipliers for off-nominal cost driver values.  
  - 1.2.3: The tool shall adjust the scale factor B based on changes to scale drivers.  

**2. Effort Computation Requirements:**  
  2.1 Effort Estimation Using Default Inputs:  
  - 2.1.1: The tool shall calculate effort using the COCOMO II equation.  
  - 2.1.2: The tool shall assume nominal effort multipliers (EM_i = 1.0).  
  - 2.1.3: The tool shall use default values for size, scale factors, and nominal effort multipliers.  
  - 2.1.4: The tool shall output the total effort in person-months.  

  2.2 Effort Estimation with Off-Nominal Cost Drivers:  
  - 2.2.1: The tool shall incorporate user-provided values for cost drivers.  
  - 2.2.2: The tool shall adjust EM_i > 1.0 for increased effort and EM_i < 1.0 for reduced effort.  
  - 2.2.3: The tool shall dynamically update effort computations based on cost driver changes.  

  2.3 Effort Scaling Factor Adjustments:  
  - 2.3.1: The tool shall compute the scale factor B using scale driver equations.  
  - 2.3.2: The tool shall propagate adjustments to scale factors into overall effort estimation.  
  - 2.3.3: The tool shall update the exponent B in real-time as scale driver inputs are modified.  

**3. Schedule Computation Requirements:**  
  3.1 Default Schedule Estimation:  
  - 3.1.1: The tool shall calculate the schedule using default calibration coefficients.  
  - 3.1.2: The tool shall assume default values for effort and schedule parameters.  
  - 3.1.3: The tool shall output the total schedule in calendar months.  

  3.2 Schedule Estimation with Adjusted Effort:  
  - 3.2.1: The tool shall recompute the schedule dynamically for updated effort values.  
  - 3.2.2: The tool shall ensure that phase-wise distribution aligns with updated schedules.  

  3.3 Phase-Wise Effort and Schedule Allocation:  
  - 3.3.1: The tool shall distribute effort and schedule across standard development phases.  
  - 3.3.2: The tool shall adjust phase allocations based on the specified development lifecycle model.  

**4. Sensitivity to Input Changes:**  
  4.1 Reactivity to Scale Driver Changes:  
  - 4.1.1: The tool shall adjust the exponent B in real-time as scale drivers are modified.  
  - 4.1.2: The tool shall provide visual feedback showing the impact of changes on total effort.  

  4.2 Impact of Effort Multipliers:  
  - 4.2.1: The tool shall demonstrate how changes to effort multipliers influence total effort.  

  4.3 Sensitivity Analysis Feature:  
  - 4.3.1: The tool shall compute and display sensitivity of effort and schedule to cost and scale drivers.  
  - 4.3.2: The tool shall highlight the most influential factors impacting effort and schedule.  

**5. Accuracy and Validation:**  
  5.1 Consistency with COCOMO II Standard:  
  - 5.1.1: The tool shall validate that calculations adhere to COCOMO II equations and ranges.  
  - 5.1.2: The tool shall flag and report invalid or out-of-range inputs.  

  5.2 Cross-Verification of Effort and Schedule:  
  - 5.2.1: The tool shall cross-verify changes in effort and schedule with updated inputs.  
  - 5.2.2: The tool shall report any inconsistencies between inputs and outputs.  

---

#### 8.3 Traceability Expectation
- Each Level 3+ requirement must map to at least one higher-level capability.  
- A **traceability matrix** must be included to document these mappings.  
- Verification and validation activities shall reference this matrix to ensure full coverage.  

---

#### 8.4 Traceability Matrix Template

| Capability (Lvl 1–2) | Requirement (Lvl 3+) | Description / Rationale | Verification Method | Validation Method |
|-----------------------|-----------------------|--------------------------|---------------------|-------------------|
| 1. General Effort and Schedule Computation | 1.1.1 | The tool shall compute effort and schedule using nominal cost drivers | Inspection of equations | Test with baseline inputs |
| 1. General Effort and Schedule Computation | 1.2.1 | The tool shall recompute effort and schedule dynamically when cost drivers are off-nominal | Code review | Test with varied cost driver inputs |
| 2. Effort Computation | 2.1.1 | The tool shall calculate effort using the COCOMO II equation | Algorithm inspection | Benchmark against published examples |
| 2. Effort Computation | 2.2.2 | The tool shall adjust EM_i > 1.0 for increased effort and EM_i < 1.0 for reduced effort | Inspection of logic | Dynamic input-output testing |
| 3. Schedule Computation | 3.3.1 | The tool shall distribute effort and schedule across standard development phases | Document inspection | Scenario-based validation |
| 4. Sensitivity to Input Changes | 4.1.2 | The tool shall provide visual feedback showing the impact of changes on total effort | UI inspection | Interactive sensitivity testing |
| 5. Accuracy and Validation | 5.1.1 | The tool shall validate that calculations adhere to COCOMO II equations and ranges | Equation audit | Standard test case validation |

*Note:* This table is illustrative. Projects must expand it to cover all requirements with explicit verification and validation mappings.
