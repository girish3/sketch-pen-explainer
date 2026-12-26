# Sketch Pen Explainer

A Codex skill for turning one idea into a handwritten teaching page. It uses loose charcoal handwriting, coloured sketch-pen headings and a simple drawing to walk the reader through a concrete example.

The skill draws inspiration from the hand-drawn whiteboard explanations on the [AsapSCIENCE YouTube channel](https://www.youtube.com/@AsapSCIENCE).

[![Profit but no cash? A timeline shows why a profitable sale can leave a shop short of cash today.](assets/handwriting-reference.png)](assets/handwriting-reference.png) | [![Where did the cash go? Coloured notes show how buying a laptop changes the mix of business assets.](assets/colour-reference.png)](assets/colour-reference.png)
:---: | :---:
**Handwriting and spacing** | **Coloured headings and diagrams**

For lessons about connections or comparisons, the skill also uses two detail references from the supplied Nicky Case learning zine excerpts.

[![Small coloured nodes connected by charcoal lines](assets/network-reference.png)](assets/network-reference.png) | [![Paired solid and crosshatched bars above a small network](assets/bar-chart-reference.png)](assets/bar-chart-reference.png)
:---: | :---:
**Nodes and edges** | **Grouped bars and a network**

## Install in Codex

Clone the repository into your personal skills directory. This keeps all four reference images alongside [SKILL.md](SKILL.md).

```sh
git clone https://github.com/girish3/sketch-pen-explainer.git "${CODEX_HOME:-$HOME/.codex}/skills/sketch-pen-explainer"
```

## Try it

Start a new Codex chat and give the skill a topic, an audience and a situation they recognise.

> $sketch-pen-explainer Explain profit and cash flow to a small shop owner. Show what happens when they pay ₹600 for a chair today, sell it for ₹1,000 and collect the money next month. Draw a timeline.

For a different subject, try a question that a sketch can answer.

> $sketch-pen-explainer Why does a queue grow even when everyone is working? Show three desks processing 6, 2 and 6 forms per hour. Draw where the forms pile up.

## Use in ChatGPT

Attach [SKILL.md](SKILL.md), the [handwriting sample](assets/handwriting-reference.png) and the [colour sample](assets/colour-reference.png) to the same chat. For a diagram, also attach the relevant detail reference above. Then ask for the page in plain language.

> Follow the attached skill and use the attached images as style references. Draw a one-page explanation of why the Moon changes shape for a curious ten-year-old.

The Markdown also works on its own. Including the images helps preserve the uneven lettering and colour choices across chats. If image generation is unavailable, the skill produces a drawing brief.

Before sharing a page, check the lettering, figures and arrows. A small change to a minus sign or arrow direction can change the lesson.
