# Job Transitions under Robot and LLM Exposure
**Evidence from the Korean Labor and Income Panel Study**

Jieun Song · Master’s thesis defense · POSTECH

[View the 40-page PDF](Defense_slides_print.pdf) · [Download the interactive deck (ZIP)](https://github.com/zieuns/thesis-defense/archive/refs/heads/main.zip)

The 36-slide presentation explores whether workers who intend to leave their jobs actually move, how exposure to robots and large language models changes when they move, and how those changes relate to hourly wages. The slides are in English, with speaker notes in Korean.

## Start here

1. Download and extract the ZIP. Keep the files and `assets/` folder together.
2. Open **`index.html`** in a browser to view the slides. No installation or local server is required.
3. To present, press **P** in the slide window. Allow pop-ups if prompted. Keep the presenter window on your own screen and share only the slide window with the audience.

## How the files work together

| File | Role | What it does |
| --- | --- | --- |
| [`index.html`](index.html) | Audience view | Displays the slides, interactive charts, searchable occupation table and appendix navigation. Open this file first. |
| [`presenter.html`](presenter.html) | Presenter view | Opens with **P** and stays in sync with the audience window. Shows the current slide, adjacent slide previews, timers and editable speaker notes. |
| [`notes.js`](notes.js) | Speaker notes and timing | Stores the Korean script (`s`) and target duration in seconds (`t`) for each slide ID. The presenter window loads the matching entry as you advance. |
| [`assets/`](assets/) | Images and fonts | Contains the figures, photographs, logos, Korean fonts and font license used by the presentation. |
| [`Defense_slides_print.pdf`](Defense_slides_print.pdf) | Print edition | Includes selected tabs and expanded figures as separate pages so readers can see them without clicking. |

## Explore the slides

- **Compare the results.** On slides 24–26, hover over **Positive**, **Negative** or **n.s.** to highlight coefficients by direction and statistical significance. On slide 26, hover over the Robot and LLM interpretations to see the corresponding estimates.
- **Reveal the summary.** On slide 28, click **Occurrence of Labor Mobility** or **Outcomes of Labor Mobility** to show the takeaway. Click again to hide it.
- **Look up an occupation.** Open **Appendix A** and search the 153 occupational groups by code or title. Filter the results by exposure group.
- **Follow the thesis numbering.** The Appendix menu opens with **Figure 5** (Exposure Concentration), followed by **Appendix A** (occupations), **B** (annual transition rates), **E** (candidate occupations) and **Q&A**.

## Present and rehearse

The large slide preview in the presenter window mirrors clicks and pointer movements to the audience screen. Use the previous and next thumbnails to navigate. The slide timer turns yellow at 80% of the target time and red when you go over.

| Action | Control |
| --- | --- |
| Next slide | →, ↓, Page Down or Space |
| Previous slide | ←, ↑, Page Up or Shift + Space |
| First or last slide | Home or End in the audience window |
| Toggle full screen | F in the audience window |
| Open or focus the presenter window | P in the audience window |
| Switch between the laser pointer and arrow | Right-click the slide or presenter preview |

### Edit the speaker notes

In the presenter window, select **편집** (Edit) to change the script or **목표** (target seconds). Use **가− / 가+** to adjust the text size. While editing, arrow keys and Space work inside the text field.

Select **저장** (Save) or press **⌘S / Ctrl+S** to save your local copy of `notes.js`. If the browser downloads a new file, replace the original `notes.js` beside `index.html` with the download. Saving locally does not update this GitHub repository.
