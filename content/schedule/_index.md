+++
title = "Schedule"
+++

<style>
:root { --accent: #3fd5ff; --accent-glow: rgba(63,213,255,0.55); --accent-soft: rgba(63,213,255,0.16); --accent-line: rgba(63,213,255,0.3); --muted: rgba(255,255,255,0.6); }

.agenda { width: 100%; border-collapse: collapse; text-align: left; table-layout: fixed; }
.agenda td { padding: 8px 12px; vertical-align: top; border-bottom: 1px solid var(--accent-soft); line-height: 1.35; }
.agenda td.time { white-space: nowrap; font-weight: bold; }

.talk-type { display: block; color: var(--accent); font-size: 0.7rem; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; text-shadow: 0 0 8px var(--accent-glow), 0 0 20px rgba(63,213,255,0.25); margin-bottom: 1px; }
.talk-title { display: block; font-weight: 500; }

.speaker-name { display: block; font-weight: 600; }
.speaker-aff { display: block; color: var(--muted); font-size: 0.9em; }

.person { display: block; margin: 0 0 2px 0; }
.person .speaker-name, .person .speaker-aff { display: inline; }
.person .speaker-aff::before { content: " · "; }

.role { display: inline-block; color: var(--accent); font-size: 0.7rem; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; text-shadow: 0 0 8px var(--accent-glow); margin-right: 8px; }
.panel-line { display: block; margin: 0 0 6px 0; }
.panel-line:last-child { margin-bottom: 0; }
.panel-line .person { display: inline; margin: 0; }
.panel-line .person:not(:last-child)::after { content: ","; color: var(--muted); margin-right: 0.35em; }

.session-title { text-align: left; font-size: 1.5rem; font-weight: bold; line-height: 1.2; margin: 0 0 20px 0 !important; padding: 0 0 0 12px; }
.session-title + .agenda { margin-top: 28px; }
section.content:has(.first-session) { padding-top: 2.5rem !important; }

.break-label { text-align: center; font-style: normal; font-size: 0.8rem; letter-spacing: 0.22em; text-transform: uppercase; color: var(--accent); text-shadow: 0 0 8px var(--accent-glow); margin: 0; padding: 0; }
section.content { padding-top: 1.25rem !important; padding-bottom: 1.25rem !important; }
section.content:has(.break-label) { padding-top: 0.5rem !important; padding-bottom: 0.5rem !important; }
.bg-alternating:has(.break-label) { border-top: 1px solid var(--accent-line); border-bottom: 1px solid var(--accent-line); box-shadow: inset 0 0 24px rgba(63,213,255,0.06); }

.cancelled-tag { display: inline-block; margin-top: 4px; padding: 1px 9px; border: 1px solid #ff7b7b; border-radius: 999px; color: #ff9a9a; font-size: 0.65rem; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; }
tr.cancelled td.time, tr.cancelled .talk-title, tr.cancelled .speaker-name, tr.cancelled .speaker-aff { opacity: 0.5; text-decoration: line-through; }
  
@media (max-width: 640px) {
  .agenda tr { display: block; padding: 8px 0; border-bottom: 1px solid var(--accent-soft); }
  .agenda td { display: block; border: none; padding: 3px 0; width: auto; }
}
</style>

<h2 class="session-title first-session">Session 1: Scene setting</h2>

<table class="agenda">
<colgroup><col style="width: 140px;"><col style="width: 45%;"><col></colgroup>
<tbody>
<tr><td class="time">09:00–09:10</td><td><span class="talk-type">Opening remarks</span></td><td><span class="speaker-name">Siobhan Sanford</span><span class="speaker-aff">RCMLR Organizing Team</span></td></tr>
<tr class="cancelled"><td class="time">09:10–09:30</td><td><span class="talk-type">Scene setter</span><span class="talk-title">A Decade of Fast Advances in AI for Science</span><span class="cancelled-tag">Cancelled</span></td><td><span class="speaker-name">Liesbeth Venema</span><span class="speaker-aff">Nature Machine Intelligence</span></td></tr>
<tr><td class="time">09:30–10:00</td><td><span class="talk-type">Keynote</span><span class="talk-title">AI policy and regulation</span></td><td><span class="speaker-name">Kimberlee Weatherall</span><span class="speaker-aff">University of Sydney</span></td></tr>
</tbody>
</table>

{{ new_block() }}

<p class="break-label"><strong>Break</strong></p>

{{ new_block() }}

<h2 class="session-title">Session 2: AI in early discovery</h2>

<table class="agenda">
<colgroup><col style="width: 140px;"><col style="width: 45%;"><col></colgroup>
<tbody>
<tr><td class="time">10:15–10:45</td><td><span class="talk-type">Invited talk</span><span class="talk-title">What a Breakthrough Looks Like in Biomedical Science</span></td><td><span class="speaker-name">Jonathan Golob</span><span class="speaker-aff">GSK AI</span></td></tr>
<tr><td class="time">10:45–11:15</td><td><span class="talk-type">Invited talk</span><span class="talk-title">Capabilities and Risks of Frontier Biology Models and Agents in Scientific Hypothesis Generation</span></td><td><span class="speaker-name">Natasha Latysheva</span><span class="speaker-aff">Google DeepMind</span></td></tr>
<tr><td class="time">11:15–12:00</td><td><span class="talk-type">Panel</span><span class="talk-title">AI Capability Claims in Biomedical Research: Keeping Up with the Evidence</span></td><td><span class="panel-line"><span class="role">Moderator</span><span class="person"><span class="speaker-name">Brittany Trang</span><span class="speaker-aff">STAT News</span></span></span><span class="panel-line"><span class="role">Panelists</span><span class="person"><span class="speaker-name">Kimberlee Weatherall</span><span class="speaker-aff">University of Sydney</span></span><span class="person"><span class="speaker-name">Jonathan Golob</span><span class="speaker-aff">GSK AI</span></span><span class="person"><span class="speaker-name">Natasha Latysheva</span><span class="speaker-aff">Google DeepMind</span></span><span class="person"><span class="speaker-name">Anna Banaszak</span><span class="speaker-aff">Phylo</span></span></span></td></tr>
</tbody>
</table>

{{ new_block() }}

<p class="break-label"><strong>Poster Session &amp; Lunch</strong></p>

{{ new_block() }}

<h2 class="session-title">Session 3: AI in clinical applications</h2>

<table class="agenda">
<colgroup><col style="width: 140px;"><col style="width: 45%;"><col></colgroup>
<tbody>
<tr><td class="time">13:00–13:30</td><td><span class="talk-type">Invited talk</span><span class="talk-title">AI’s Hippocratic Oath: Is “Do No Harm” Possible in a World of Biased Data?</span></td><td><span class="speaker-name">Mercy Asiedu</span><span class="speaker-aff">Google Research</span></td></tr>
<tr><td class="time">13:30–14:00</td><td><span class="talk-type">Invited talk</span><span class="talk-title">Deep Learning in Medicine: Some Lessons from Epidemiology and Genomics</span></td><td><span class="speaker-name">Lyle Palmer</span><span class="speaker-aff">Adelaide University</span></td></tr>
<tr><td class="time">14:00–14:45</td><td><span class="talk-type">Poster orals</span></td><td><span class="person"><span class="speaker-name">Stephen Peng</span><span class="speaker-aff">Boston Consulting Group</span></span><span class="person"><span class="speaker-name">Alyssa Unell</span><span class="speaker-aff">Stanford University</span></span><span class="person"><span class="speaker-name">Saanvi Subramanian</span><span class="speaker-aff">CalTech</span></span></td></tr>
</tbody>
</table>

{{ new_block() }}

<p class="break-label"><strong>Break</strong></p>

{{ new_block() }}

<h2 class="session-title">Session 4: Reflections and solutions</h2>

<table class="agenda">
<colgroup><col style="width: 140px;"><col style="width: 45%;"><col></colgroup>
<tbody>
<tr><td class="time">15:10–15:40</td><td><span class="talk-type">Keynote</span><span class="talk-title">Closing the AI Trust Gap: From Capability Claims to Measurable Assurance</span></td><td><span class="speaker-name">Fang Chen</span><span class="speaker-aff">University of Technology Sydney</span></td></tr>
<tr><td class="time">15:40–16:00</td><td><span class="talk-type">Case study</span><span class="talk-title">Deeply Personalised Computing Matters: Our Health in Our Hands as a Case Study on Closing the Translation Gap</span></td><td><span class="speaker-name">Hanna Suominen</span><span class="speaker-aff">Australian National University</span></td></tr>
<tr><td class="time">16:00–16:45</td><td><span class="talk-type">Panel</span><span class="talk-title">From Diagnosis to Practice: How Can We Close the Translation Gap in Biomedical AI?</span></td><td><span class="panel-line"><span class="role">Moderator</span><span class="person"><span class="speaker-name">Mohana Basu</span><span class="speaker-aff">Nature</span></span></span><span class="panel-line"><span class="role">Panelists</span><span class="person"><span class="speaker-name">Fang Chen</span><span class="speaker-aff">UTS</span></span><span class="person"><span class="speaker-name">Hanna Suominen</span><span class="speaker-aff">ANU</span></span><span class="person"><span class="speaker-name">Mercy Asiedu</span><span class="speaker-aff">Google Research</span></span><span class="person"><span class="speaker-name">Lyle Palmer</span><span class="speaker-aff">Adelaide University</span></span></span></td></tr>
<tr><td class="time">16:45–Close</td><td><span class="talk-type">Closing remarks</span></td><td><span class="speaker-name">Julia Meister</span><span class="speaker-aff">RCMLR Organizing Team</span></td></tr>
</tbody>
</table>

{{ new_block() }}

<p class="break-label"><strong>End</strong></p>
