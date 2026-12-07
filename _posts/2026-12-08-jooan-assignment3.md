---
title: "Assignment 3: Roomers and Riveters in Wartime Ypsilanti"
permalink: /assignment3/
date: 2026-12-08T01:00:00+04:00
last_modified_at: 2026-12-08T01:00:00+04:00
tags:
  - LLM
  - Geocoding
  - Interactive Map
  - R
---

## Introduction

In 1943, Ypsilanti was a small college town beside what its own city directory called the largest bomber plant in the world: Ford's Willow Run, about two miles east of the city. For this assignment I used a large language model (LLM) to turn five pages of that directory into a dataset of 211 residents, then geocoded and mapped them.

This post asks: **what can an LLM carry from a printed directory to a map, and what still depends on a human reader?** The wartime story I expected to see as a cluster on my map was not there. It was hidden in a single letter.

## The Source and the Sample

The 1943 Polk directory is a 420 page commercial publication with an alphabetical list of residents, a street guide of householders by address, and a classified business section. It is not a neutral record: advertisements frame every page, and names in **bold capitals** are paid listings. The directory documented the city while selling space to it.

I chose the first five pages of surnames beginning with A (directory pages 18 to 22), 211 people, for three reasons. Only the alphabetical list gives occupations and employers, which I needed to question the map. A surname's first letter has little to do with where someone lives, so the sample spreads across the city, while a few streets from the street guide would cluster by design. And these pages contain every difficulty I wanted to test: abbreviations, symbols, bold names, and wrapped entries. I stopped at five pages so that every row could be checked against the scan.

Most people in the directory have died, but their descendants have not, and the data records sensitive details such as widowhood and lodging. The [published dataset]({{ '/assets/assignment3/ypsilanti1943_A_pp18-22_public.csv' | relative_url }}) therefore replaces names with IDs (P001 to P211), as well as three employer names containing the person's own surname. Because the scan is public, an ID can be traced back to a name, so this is not perfect anonymity. It is a small act of care toward people who never agreed to become data.

## Modeling the Data

![]({{ '/assets/images/a3_directory_entries.png' | relative_url }})
*Figure 1. Two entries on directory page 21: a wife employed at Willow Run, and her husband in the Marines, at the same address.*

Before asking a model to read the directory, I had to decide what its 1943 readers took for granted. One entry can hold up to nine kinds of information, which I modeled as fourteen columns. What surprised me was how differently each is encoded: words, abbreviations from the key on page 16 (`h`, `r`, `wid`, `USA`), symbols (an asterisk marks arrivals after January 1, 1942), and pure typography. The most important code, `(WR)`, is not in the key at all; I identified it as Willow Run from the directory's description of the bomber plant.

Some columns rest on my own assumptions, so a [data dictionary]({{ '/assets/assignment3/ypsilanti1943_A_pp18-22_data_dictionary.csv' | relative_url }}) marks each as printed, expanded from the key, or inferred. I inferred gender from first names and "Mrs" to count women at Willow Run. The code `r` needed more care: the key defines it as "resides or rooms," which covers lodgers but also adult children living with their parents. To tell them apart, I added a column recording whether a householder with the same surname lives at the same address. Since every sampled surname begins with A, that householder would also be in the data.

Broman and Woo's (2018) spreadsheet advice reads almost like a list of the directory's habits. They warn against blank cells for repeated values, which force readers to infer the value from position (4). The directory does exactly this with a dash (`—`) that repeats the surname above, so every dash was filled in. They also warn against using font as data (7 to 8). I nearly erased the bold capitals when normalizing names, and only after reading their article did I add a `paid_bold_listing` column.

## Extraction with an LLM

Following the assignment's suggestion, I showed Claude (Opus 5.5) the abbreviation key and the first page, asked it to explain how an entry is built, and had it draft a reusable prompt. The prompt asked the model to transcribe only what is printed, gave four worked examples, kept each full printed line in an `original_text` column so every interpretation could be checked, and required a NOTES section listing anything skipped or uncertain. After reading the remaining pages, I added three rules (v2). Below are those rules (2, 10 and 11), with the rule that defines `(WR)` (6):

```
2. If a surname is printed alone at the top of the page (for example "Albertson"),
   it is a running heading. Do not make a row for it. Use it as the surname for
   the "—" entries that follow.
6. "(WR)" after Ford means Ford's Willow Run bomber plant. "Ford" without (WR)
   is a different Ford workplace and must not be marked as Willow Run.
10. Entries in BOLD CAPITALS are paid business listings. Write the name in
    normal capitalization.
11. Organizations, clubs, churches, buildings and businesses that are not
    people (for example "American Legion 117 S Huron") get no row.
```

Checking all 211 rows against the scans, I found no misread characters and no missing people. The model even handled situations that no rule covered. When a spouse's parentheses included a shop name, it recorded the shop as an employer. It did not mistake residents of "Ford blvd" for Ford employees. And when it met a misprinted "Word (WR)," it copied the line exactly and flagged it for me. What it could not do was supply meaning the page never prints. The key does not explain `(WR)`, so that meaning entered the data only because I wrote it into the prompt.

![Claude's output for directory page 21: a CSV table followed by a NOTES section]({{ '/assets/images/a3_llm_output.png' | relative_url }})
*Figure 2. Claude's output for directory page 21. The NOTES section lists everything the model skipped or was unsure about.*

Finding zero errors was a relief, but it was only known because every line had been checked. The model produced each page in seconds; checking took far longer. The LLM did not remove the work but moved it from typing to judging, matching Stewart and Sinha's (2025) finding that LLM errors concern format and interpretation more than facts. Even the scan was not a perfect answer key: it contains the "Word" misprint, a name spelled two ways, and an entry out of alphabetical order. In the end, deciding what was correct was up to me.

## Geocoding

The LLM's work ended at the table. Reaching the map required a second machine, whose output again had to be judged by a person. Of the 201 Ypsilanti addresses I geocoded with the course notebook and Nominatim, 179 were reported as successes, but some were false: "4545 Washington" received the exact coordinates of a different address, and three houses on Frederick Street shared one point in the middle of the street. A failed address is easy to spot because it has no point on the map, but a wrong point looks exactly like a correct one.

![Geocoding results in which three different Frederick Street addresses share the same coordinates]({{ '/assets/images/a3_geocoding_false_match.png' | relative_url }})
*Figure 3. Three different houses on Frederick Street (two people live at number 32), all returned with identical coordinates.*

As Gregory et al. insist, automated geoparsing must be checked by the researcher (139 to 140). One failure was my own doing: adding "Street" to every address printed without a street type broke addresses that are Roads today. Several of the 22 failures lay on the edge of town, so the map of 178 people likely underrepresents outlying wartime housing.

## The Map

<div style="width:100%; height:70vh;">
  <iframe src="{{ '/assets/maps/ypsilanti1943_map.html' | relative_url }}"
          style="width:100%; height:100%; border:0;" loading="lazy"></iframe>
</div>
*The map has six layers, from all residents to people in military service. Use the checkboxes to switch them on and off. Points are offset by a few meters so that people in the same house do not overlap. Click a point for details.*

Because the Willow Run plant stood east of the city, I expected its workers to cluster on the east side. The map showed otherwise: they are spread across the city like everyone else, and a slightly smaller share lived east of the Huron River (30 percent, against 36 percent of other residents).

The difference was not **where** people lived but **how**. Half of all mapped residents were coded `r`. Among Willow Run workers the share rose to 61 percent, among women at Willow Run to 80 percent, and among newcomers since 1942 to 82 percent. The household column shows who these residents were. In the military layer, 10 of the 13 people coded `r` shared a surname with their householder. They were most likely sons living at their parents' homes. Among newcomers, only 4 of 18 did. I call residents with no same surname householder likely lodgers. They made up 29 percent of all mapped residents, but 64 percent of newcomers. These are likely rather than certain lodgers, since a married daughter living with her parents would look the same. Still, the pattern is clear. The war did not create a new neighborhood; it moved into spare rooms across the existing city.

![The map with the likely lodger and newcomer layers switched on]({{ '/assets/images/a3_map_lodgers_newcomers.png' | relative_url }})
*Figure 4. Likely lodgers (orange) and newcomers since 1942 (blue). Both appear across the city, not in one district.*

Wartime work also shows in the entries themselves. Women made up 21 of the 51 Willow Run workers in my sample, more than the "up to one third" Ford reports for the plant at its peak. Wives usually appear only in parentheses after a husband's name, yet working wives received their own lines: on page 21, a wife is listed at Willow Run while her husband serves in the Marines (P148 and P149). On page 22, a woman's occupation is simply "riveter" (P197), at the plant associated with Rosie the Riveter.

Looking only at the map, I would have seen no pattern; the story appeared when I went back to the entries. As Gregory et al. argue, the map is not the final product but a reason to return to the source (146).

## Scale

At the scale of the full directory, the balance between machine and human would have to change. With over ten thousand entries, line by line checking is impossible, so accuracy would have to be measured on a hand-checked sample, as Stewart and Sinha did. The directory also offers its own check: the street guide lists the same households by address, so the two sections could validate each other. Comparing editions from before and after the war could show whether the lodgers of 1943 stayed and became householders, although changing street names would then require a historical gazetteer rather than today's OpenStreetMap.

## Conclusion

What can an LLM carry from a printed directory to a map? In my case, almost all of the text: the model made no character errors and even handled cases my rules did not cover. What still depended on a human reader was everything the page means without saying it: the unexplained code `(WR)`, the double meaning of `r`, the bold type of paid listings, and "successful" coordinates pointing to the wrong place. The most important finding also came from that human reading. It was not a cluster on the map but a single letter in each line, which showed that Ypsilanti absorbed the war into its existing homes.

## References

Broman, Karl W., and Kara H. Woo. "Data Organization in Spreadsheets." *The American Statistician* 72, no. 1 (2018): 2 to 10. https://doi.org/10.1080/00031305.2017.1375989

Ford Motor Company. "Rosie the Riveter." https://corporate.ford.com/articles/history/rosie-the-riveter/

Gregory, Ian, Christopher Donaldson, Andrew Hardie, and Paul Rayson. "Modeling Space in Historical Texts." In *The Shape of Data in Digital Humanities*, edited by Julia Flanders and Fotis Jannidis, 133 to 149. Routledge, 2019.

R. L. Polk & Co. *Polk's Ypsilanti City Directory 1943*. R. L. Polk & Co., 1943.

Stewart, Spencer Dean, and Sanskriti Sinha. "Retrieving Information from Unstructured Historical Sources Using Large Language Models." *Computational Humanities Research* 1 (2025): e17. https://doi.org/10.1017/chr.2025.10019

## Generative AI Statement

I used Claude (Opus 5.5) throughout this assignment: to draft the extraction prompt, to extract the five pages, to check every row against the scans with me, to write the code for cleaning, checking the geocoding, and preparing the map layers, and to help draft and edit this post from my own answers and decisions. All prompts, model outputs, and cleaning steps are recorded, and the choices of source, pages, columns, and interpretation are my own.
